---
title: Python 装饰器（四）标准库实战与避坑
date: 2026-12-11
tags:
  - Python
  - 装饰器
  - 教程
  - 标准库
  - 最佳实践
aliases:
  - 装饰器实战
  - 装饰器避坑
  - Python 装饰器最佳实践
related:
  - "[[Python 装饰器/Python 装饰器（三）类装饰器与叠加顺序]]"
  - "[[知识积累/编程/教程/python/python库/Python time 库]]"
  - "[[知识积累/编程/教程/python/python库/Python dataclasses 库]]"
---

# Python 装饰器（四）标准库实战与避坑

前三篇把机制讲完。本篇看标准库怎么写装饰器、工程里怎么用，以及最容易翻车的十来个坑。

## 一、内置三件套

### 1. `@property`

```python
class Circle:
    def __init__(self, r):
        self._r = r

    @property
    def radius(self):
        return self._r

    @radius.setter
    def radius(self, v):
        if v <= 0:
            raise ValueError("半径必须为正")
        self._r = v
```

- 只有 getter → 只读属性，赋值抛 `AttributeError`；
- `@x.setter` / `@x.deleter` 是 `property` 对象自带的方法，不是独立装饰器；
- 计算属性每次访问都会重新计算，适合轻量逻辑。

`functools.cached_property`（3.8+）把结果缓存到实例 `__dict__`：

```python
import functools

class Circle:
    @functools.cached_property
    def area(self):
        print("  计算 area")
        return 3.14159 * self.radius ** 2
```

实测：

```text
c = Circle(2)
c.area   # 打印「计算 area」，返回 12.56636
c.area   # 不再打印，直接返回缓存值
```

> [!warning] 缓存失效陷阱
> 修改 `radius` 后 `area` 不会自动重算——`cached_property` 只缓存一次。属性之间存在派生关系时，要么在 setter 里手动 `self.__dict__.pop("area", None)`，要么不要缓存。

### 2. `@staticmethod` 与 `@classmethod`

| | 实例方法 | `@classmethod` | `@staticmethod` |
| --- | --- | --- | --- |
| 第一个参数 | `self` | `cls` | 无 |
| 可访问类/实例 | 都行 | 类 | 都不行（只能显式传） |
| 典型用途 | 操作实例 | 替代构造函数、类级操作 | 工具函数、与类逻辑相关但不需要状态 |
| 叠加顺序 | — | 必须最外层 | 两种顺序都行（3.10+） |

替代构造函数的经典写法：

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    @classmethod
    def from_tuple(cls, pair):
        return cls(*pair)

p = Point.from_tuple((1, 2))
print(p.x, p.y)   # → 1 2
```

### 3. 何时用类方法而不是模块函数

- 逻辑强依赖类（需要 `cls` 创建实例、访问类属性）：用 `classmethod`；
- 纯工具、与类无关：模块级函数更简单，不必为了「看起来像 OOP」而用 `staticmethod`。

## 二、`functools` 家族

### 1. `lru_cache` / `cache`

```python
import functools

@functools.cache                       # 3.9+，等价于 lru_cache(maxsize=None)
def fib(n: int) -> int:
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(20))          # → 6765
print(fib.cache_info()) # → CacheInfo(hits=18, misses=21, maxsize=None, currsize=21)
```

要点：

- 参数必须**可哈希**，`list`、`dict` 作参数会直接 `TypeError`；
- `maxsize=None` 表示不淘汰，长期运行的程序要注意内存；
- 被缓存的函数保持原签名（元信息处理由 C 实现内部完成）；
- `cache_clear()` 清空缓存，测试里常用。

> [!warning] 别在实例方法上随便用
> `@lru_cache` 在方法上时，`self` 会进入缓存键，实例因此被缓存引用、无法回收；`maxsize=None` 时相当于内存泄漏。要做「按实例缓存」，考虑在类外部键控缓存，或用 `functools.cached_property` 这类实例级方案。

### 2. `singledispatch`

按第一个参数类型分派，比 `isinstance` 长链干净：

```python
from functools import singledispatch

@singledispatch
def to_json(obj):
    raise TypeError(f"不支持的类型: {type(obj)}")

@to_json.register
def _(obj: int):
    return f'{{"int": {obj}}}'

@to_json.register
def _(obj: str):
    return f'"{obj}"'

print(to_json(1), to_json("x"))   # → {"int": 1} "x"
```

注册推荐用类型注解（3.7+），也支持 `@to_json.register(SomeType)` 显式写法；`singledispatchmethod`（3.8+）用于方法。

### 3. `total_ordering`

只实现 `__eq__` 与一个比较运算符，剩下的自动补齐：

```python
from functools import total_ordering

@total_ordering
class Version:
    def __init__(self, major, minor):
        self.major, self.minor = major, minor
    def __eq__(self, other):
        return (self.major, self.minor) == (other.major, other.minor)
    def __lt__(self, other):
        return (self.major, self.minor) < (other.major, other.minor)

print(Version(1, 2) < Version(1, 10), Version(2, 0) >= Version(1, 9))  # → True True
```

### 4. `functools.partial` 不是装饰器

`partial` 用于「固定部分参数、生成新可调用对象」，常和装饰器工厂一起用（见第二篇的 `logged` 双模式写法），但它本身不接收函数作为被装饰对象——别混淆。

## 三、实战模式

### 1. 计时器（同步版）

```python
import functools
import time

def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed = time.perf_counter() - start
            print(f"{func.__name__} 耗时 {elapsed:.4f}s")
    return wrapper
```

`try/finally` 保证异常路径也记录耗时。`perf_counter` 的语义见 [[知识积累/编程/教程/python/python库/Python time 库|Python time 库]]（该笔记里已有「计时装饰器」小节，可以对照）。

### 2. 重试 + 指数退避

```python
import functools
import time

def retry(attempts=3, backoff=0.5, exceptions=(Exception,)):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            delay = backoff
            for i in range(1, attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions:
                    if i == attempts:
                        raise
                    time.sleep(delay)
                    delay *= 2
        return wrapper
    return decorator
```

只捕获明确的异常类型，别写裸 `except Exception` 吞掉所有错误。

### 3. 注册表（路由/插件风格）

```python
ROUTES = {}

def route(path, methods=("GET",)):
    def decorator(func):
        ROUTES[path] = (func, methods)
        return func
    return decorator

@route("/")
def index():
    return "home"
```

Flask 的 `@app.route`、FastAPI 的 `@app.get` 都是这个模式：装饰时登记，框架启动时集中读取。具体框架用法见 [[知识积累/编程/后端/FastAPI|FastAPI]]。

### 4. 参数校验

```python
def require_positive(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        for value in (*args, *kwargs.values()):
            if isinstance(value, (int, float)) and value < 0:
                raise ValueError(f"{func.__name__} 不接受负数: {value}")
        return func(*args, **kwargs)
    return wrapper

@require_positive
def sqrt(x):
    return x ** 0.5
```

校验逻辑只做一层，别把业务规则塞进装饰器。

## 四、类型提示：让装饰器不破坏签名

`wraps` 保住的是**运行时**签名，静态检查器（mypy/pyright）不会只看它。最简单可用但丢信息的注解：

```python
from typing import Any, Callable

def logged(func: Callable[..., Any]) -> Callable[..., Any]:
    ...
```

要保留参数类型与返回值，用 `ParamSpec`（3.10+）：

```python
from typing import Callable, ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

def logged(func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        print("调用", func.__name__)
        return func(*args, **kwargs)
    return wrapper

@logged
def greet(name: str, times: int = 1) -> str:
    return f"hi {name}" * times
```

静态检查器看到 `greet` 仍是 `(name: str, times: int = 1) -> str`，`greet(1)` 会直接报类型错误。

如果装饰器会**额外注入参数**，用 `Concatenate`（3.10+）：

```python
from typing import Concatenate

def require_user(func: Callable[Concatenate[str, P], R]) -> Callable[Concatenate[str, P], R]:
    @functools.wraps(func)
    def wrapper(user: str, *args: P.args, **kwargs: P.kwargs) -> R:
        print(f"{user} 访问")
        return func(user, *args, **kwargs)
    return wrapper
```

> [!tip] 运行时签名
> `inspect.signature()` 会沿 `__wrapped__` 找到原签名；`inspect.signature(f, follow_wrapped=False)` 能看到 wrapper 的真实形参。框架或序列化工具如果遇到「签名对不上」，先从 `wraps` 缺失查起。

## 五、陷阱清单

### 1. async 函数被同步装饰器包装

```python
import functools
import inspect

def sync_wrap(func):
    @functools.wraps(func)
    def wrapper(*a, **k):
        return func(*a, **k)   # 返回的是协程对象，不是结果
    return wrapper

@sync_wrap
async def fetch():
    return 1

inspect.iscoroutinefunction(fetch)   # → False（被变成了普通函数）
```

调用本身不报错（返回协程对象，`await` 仍可用，但不 `await` 会有 RuntimeWarning），真正的危害是：

- `iscoroutinefunction` 变成 `False`，FastAPI 等框架据此决定是否 `await`，会出错；
- 同步 wrapper 里「调用前/后」的代码在协程真正执行之前就结束了，计时、日志、事务都会错位。

正确做法是检测并写 async wrapper：

```python
import functools
import inspect
import time

def async_timed(func):
    if inspect.iscoroutinefunction(func):
        @functools.wraps(func)
        async def wrapper(*args, **kwargs):
            start = time.perf_counter()
            try:
                return await func(*args, **kwargs)
            finally:
                print(f"{func.__name__} 耗时 {time.perf_counter() - start:.4f}s")
        return wrapper
    ...
```

### 2. 叠加顺序改变缓存语义

`@lru_cache` 与日志/计时的排列见第三篇实测：缓存在外层时，命中不进入内层；在内层时，日志每次都会打印。

### 3. 装饰器在导入时做重 IO

数据库连接、网络请求、读大文件都放在装饰器主体里，会让模块导入变慢甚至失败，测试里尤其明显。装饰时只做轻量登记；重资源延迟到首次调用（lazy）里做。

### 4. 忘记 `wraps` 导致框架互相覆盖

两个路由处理函数被装饰后 `__name__` 都是 `wrapper`，按名字注册的框架会把它们当成同一个。永远 `wraps`。

### 5. `@property` 与普通装饰器顺序

见第三篇：`property` 必须在外层；否则得到的是方法而不是属性。

### 6. 缓存函数不可哈希的参数

列表、字典、集合、未实现 `__hash__` 的对象不能作为 `lru_cache` 的参数。

### 7. 装饰器修改签名带来隐性契约

给 wrapper 增加必填参数（如 `require_user` 注入 `user`），会让调用方与框架的签名检查失配。要么用 `Concatenate` 明确类型，要么把注入做成可选/关键字参数。

### 8. 闭包/局部函数不可 pickle

模块级的装饰函数通常可 pickle（`wraps` 把 `__qualname__` 改回原名，pickle 按名字找得到）；但装饰器定义在函数内部、或 wrapper 没有可解析的模块级名字时，`multiprocessing` 会失败。

### 9. 异常被装饰器吞掉

`except Exception: pass` 的「静默重试/静默日志」会让 bug 消失得无影无踪。装饰器只处理它明确负责的异常。

## 六、最佳实践清单

- [ ] 每个装饰器都加 `functools.wraps`；
- [ ] 公开的装饰器用 `ParamSpec` / `Concatenate` 标注类型；
- [ ] 装饰器只做一件事，参数用 dataclass 或关键字参数组织；
- [ ] 不在装饰时做重 IO；异常路径也要覆盖（`try/finally`）；
- [ ] 明确 async 支持（检测 `iscoroutinefunction`）；
- [ ] 叠加顺序写进注释或文档；
- [ ] 为装饰器本身写测试：元信息、异常、边界参数、多次调用共享状态；
- [ ] 不要在装饰器里修改函数签名去「偷」参数，除非调用方明确约定。

## 七、小练习

### 练习 1：写 `@async_timed`

同时支持同步与异步函数，异常时也打印耗时，并保证 `iscoroutinefunction` 对 async 函数仍为 `True`。

> [!success]- 参考答案
> ```python
> import functools
> import inspect
> import time
>
> def async_timed(func):
>     if inspect.iscoroutinefunction(func):
>         @functools.wraps(func)
>         async def wrapper(*args, **kwargs):
>             start = time.perf_counter()
>             try:
>                 return await func(*args, **kwargs)
>             finally:
>                 print(f"{func.__name__} 耗时 {time.perf_counter() - start:.4f}s")
>         return wrapper
>     @functools.wraps(func)
>     def wrapper(*args, **kwargs):
>         start = time.perf_counter()
>         try:
>             return func(*args, **kwargs)
>         finally:
>             print(f"{func.__name__} 耗时 {time.perf_counter() - start:.4f}s")
>     return wrapper
> ```

### 练习 2：用 `singledispatch` 扩展 `to_json`

让 `to_json` 支持 `int`、`str`、`list` 三种类型，列表递归序列化。

> [!success]- 参考答案
> ```python
> from functools import singledispatch
>
> @singledispatch
> def to_json(obj):
>     raise TypeError(f"不支持的类型: {type(obj)}")
>
> @to_json.register
> def _(obj: int):
>     return str(obj)
>
> @to_json.register
> def _(obj: str):
>     return f'"{obj}"'
>
> @to_json.register
> def _(obj: list):
>     return "[" + ", ".join(to_json(x) for x in obj) + "]"
>
> print(to_json([1, "a", 2]))   # → [1, "a", 2]
> ```

### 练习 3：缓存与日志

`@lru_cache` 与 `@logged` 叠加时，想让日志只在「真正计算」时打印，应该谁在外层？

> [!success]- 参考答案
> `@lru_cache` 在外层：`@lru_cache` → `@logged` → 原函数。命中时外层直接返回，内层日志不执行；未命中才进入 `logged` 并打印。

## 八、系列总结

四篇一句话：

1. `@deco` 是 `f = deco(f)`：定义时装饰，调用时 wrapper；闭包记住原函数；`wraps` 保元信息。
2. 要参数就加一层：工厂 → 装饰器 → wrapper；参数在装饰时求值一次。
3. 类可作装饰器（`__call__`，方法场景加 `__get__`），装饰器也可接收类；叠加 `f = a(b(f))`，装饰自下而上、调用自上而下。
4. 标准库把装饰器用在属性、缓存、分派、排序上；工程上重点是 `wraps`、`ParamSpec`、async 与顺序语义。

速查：

| 需求 | 写法 |
| --- | --- |
| 无参包装 | 两层闭包 + `wraps` |
| 需要配置参数 | 三层闭包（工厂） |
| 需要状态或复杂配置 | 类装饰器 + `update_wrapper` |
| 方法上用类装饰器 | 补 `__get__` |
| 注册/修改类 | 类装饰器（收类返类） |
| 保留类型签名 | `ParamSpec` / `Concatenate` |
| async 函数 | 检测 `iscoroutinefunction`，写 async wrapper |

相关笔记：[[知识积累/编程/教程/python/Python 迭代器与生成器|Python 迭代器与生成器]] · [[知识积累/编程/教程/python/python库/Python dataclasses 库|Python dataclasses 库]] · [[知识积累/编程/教程/python/python库/Python time 库|Python time 库]] · [[知识积累/编程/后端/FastAPI|FastAPI]]

---
title: Python 装饰器（二）带参数的装饰器
date: 2026-12-11
tags:
  - Python
  - 装饰器
  - 教程
  - 装饰器工厂
  - 闭包
aliases:
  - 带参数的装饰器
  - 装饰器工厂
  - Python 装饰器参数
related:
  - "[[Python 装饰器（一）语法糖与执行时机]]"
  - "[[Python 装饰器（三）类装饰器与叠加顺序]]"
---

# Python 装饰器（二）带参数的装饰器

真实的装饰器经常要配置：`@retry(3)`、`@timeout(5)`、`@permission("admin")`、`@tag("api")`。但 `@deco` 只接收一个函数参数——**参数放哪儿**？

答案是再加一层：让装饰器本身是一个「返回装饰器的函数」。本篇把三层嵌套、求值顺序和常见错误拆开。

## 一、问题：参数放在哪一层

`@deco` 的语义是 `deco(f)`。如果写成 `@deco(args)`，Python 先求值 `deco(args)`，再把 `def f` 得到的函数传给它，即：

```python
f = deco(args)(f)
```

所以参数化装饰器必须返回一个「还能再接收函数」的东西——通常是一个内层函数：

```text
deco(args)      ->  decorator      # 第一层：接收参数
decorator(f)    ->  wrapper        # 第二层：接收函数
wrapper(...)    ->  执行            # 第三层：真正的调用
```

三层各司其职，缺一层都不行。

## 二、三层嵌套模板

```python
import functools

def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator
```

逐层对应：

- `repeat(times)`：装饰器工厂，只负责保存参数；
- `decorator(func)`：真正的装饰器，拿到函数；
- `wrapper(*args, **kwargs)`：替换后的函数。

加上轨迹打印后使用：

```python
import functools

def repeat(times):
    print(f"[factory] repeat({times}) 被调用")
    def decorator(func):
        print(f"[decorator] 装饰 {func.__name__}")
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def hello(name):
    print("  Hello,", name)
    return name

print("[main] 定义完成")
print("返回:", hello("World"))
```

```text
[factory] repeat(3) 被调用
[decorator] 装饰 hello
[main] 定义完成
  Hello, World
  Hello, World
  Hello, World
返回: World
```

工厂在**定义时**调用一次，`decorator` 紧接着调用一次，`wrapper` 只在调用时执行。

## 三、求值顺序，一步一步拆

`@repeat(3)` 挂在 `def hello` 上，等价于：

```python
hello = repeat(3)(hello)
```

执行顺序固定为：

1. 求值 `repeat` 与参数表达式 `3`；
2. 调用 `repeat(3)`，得到 `decorator`（闭包里存着 `times=3`）；
3. 用 `decorator(hello)` 装饰函数，得到 `wrapper`；
4. `hello = wrapper`。

注意第 2 步只发生一次：**参数在装饰时求值并固定**。如果参数是可变对象（列表、字典），所有调用共享同一份——这是后文第三个坑。

## 四、`@deco` 与 `@deco()` 的混用陷阱

`@deco` 与 `@deco()` 不是同一件事：

| 写法 | 实际执行 | 结果 |
| --- | --- | --- |
| `@deco` | `f = deco(f)` | 正常（`deco` 是两层的普通装饰器） |
| `@deco()` | `f = deco()(f)` | 若 `deco` 是三层工厂且无必填参数，正常 |
| `@deco` 用在三层工厂上 | `f = deco(f)` | `f` 变成 `decorator`，调用时报参数不匹配 |
| `@deco()` 用在两层装饰器上 | `f = deco()(f)` | `deco()` 缺 `func`，装饰时即 TypeError |

示例（三层工厂误写成两层）：

```python
@repeat
def hi():
    ...
```

展开是 `hi = repeat(hi)`：`repeat` 把 `hi` 当成 `times`，返回 `decorator`。直到第一次真正调用 `hi()`，才会因 `decorator` 缺 `func` 报：

```text
TypeError: repeat.<locals>.decorator() missing 1 required positional argument: 'func'
```

## 五、让同一个装饰器同时支持两种写法

有时候希望 `@logged` 和 `@logged(prefix="[DB]")` 都能用。标准做法是用 `func=None` 做哨兵：

```python
import functools

def logged(func=None, *, prefix="[LOG]"):
    if func is None:                       # 被当成 @logged(...) 调用了
        return functools.partial(logged, prefix=prefix)
    @functools.wraps(func)                 # 被当成 @logged 调用了
    def wrapper(*args, **kwargs):
        print(prefix, func.__name__)
        return func(*args, **kwargs)
    return wrapper
```

- `@logged` → `logged(f)`，`func` 是函数，走正常路径；
- `@logged(prefix="[DB]")` → `logged(prefix="[DB]")`，`func is None`，返回 `partial`，稍后再接收函数。

`*` 强制后续参数为关键字参数，避免「第一个位置参数到底是函数还是配置」的歧义。这种写法可读性一般，简单场景更推荐拆成两个装饰器或统一用工厂形式。

## 六、用 dataclass 组织参数

参数一多，函数签名会膨胀。用 dataclass 把配置集中起来，默认值、校验、类型提示都更清楚：

```python
from dataclasses import dataclass, field

@dataclass
class RetryConfig:
    attempts: int = 3
    delay: float = 0.5
    exceptions: tuple[type[Exception], ...] = (ValueError,)

def retry(cfg: RetryConfig | None = None):
    cfg = cfg or RetryConfig()
    if cfg.attempts < 1:
        raise ValueError("attempts 必须 >= 1")
    ...
```

这样调用方可以 `@retry()`、`@retry(RetryConfig(attempts=5))`，也可以复用同一份配置。参考 [[知识积累/编程/教程/python/python库/Python dataclasses 库|Python dataclasses 库]]。

## 七、常见错误

### 1. 参数在装饰时求值，可变默认值共享

```python
def tag(labels=[]):          # 错误：所有被装饰函数共享同一个列表
    def decorator(func):
        func.tags = labels
        return func
    return decorator
```

改用 `None` 哨兵，在 `decorator` 内部新建：

```python
def tag(labels=None):
    def decorator(func):
        func.tags = list(labels or [])
        return func
    return decorator
```

### 2. 忘记 `return decorator`

工厂返回 `None`，`@deco(x)` 在装饰时就报 `TypeError: 'NoneType' object is not callable`。

### 3. 把 `wraps` 加错层

`wraps` 必须加在最终替换函数 `wrapper` 上。加在工厂或 `decorator` 上不起作用，还可能覆盖错误对象的元信息。

### 4. 参数名与 wrapper 参数名相同

```python
def retry(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(times, *args, **kwargs):   # 遮蔽了外层的 times
            ...
    return decorator
```

内层参数名与工厂参数重名时，闭包读到的不是你以为的那个值。给内外层用不同名字。

### 5. 以为参数每次调用都会重新求值

参数只在装饰时求值一次。想「每次调用读最新配置」，把配置读取放进 `wrapper`。

## 八、小练习

### 练习 1：实现 `@retry`

要求：`max_attempts` 次内成功则返回结果；全部失败抛出最后一次异常；尝试之间等待 `delay` 秒。

> [!success]- 参考答案
> ```python
> import functools
> import time
>
> def retry(max_attempts=3, delay=0.0, exceptions=(Exception,)):
>     def decorator(func):
>         @functools.wraps(func)
>         def wrapper(*args, **kwargs):
>             for attempt in range(1, max_attempts + 1):
>                 try:
>                     return func(*args, **kwargs)
>                 except exceptions:
>                     if attempt == max_attempts:
>                         raise
>                     time.sleep(delay)
>         return wrapper
>     return decorator
>
> calls = 0
> @retry(max_attempts=3, delay=0)
> def flaky():
>     global calls
>     calls += 1
>     if calls < 3:
>         raise ValueError("还没好")
>     return "ok"
>
> print(flaky(), calls)   # → ok 3
> ```

### 练习 2：实现 `@tag`

把标签写入 `func.tags` 列表，多个函数互不共享。

> [!success]- 参考答案
> ```python
> def tag(*labels):
>     def decorator(func):
>         func.tags = list(labels)
>         return func
>     return decorator
>
> @tag("api", "public")
> def index(): pass
>
> @tag("admin")
> def dashboard(): pass
>
> print(index.tags)                    # → ['api', 'public']
> print(dashboard.tags)                # → ['admin']
> print(index.tags is dashboard.tags)  # → False
> ```

### 练习 3：解释现象

下面代码为什么第一次调用没有打印 `Hello`？

```python
def repeat(times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat
def hello(name):
    print("Hello,", name)

hello("World")
```

> [!success]- 参考答案
> `@repeat` 等价于 `hello = repeat(hello)`：`repeat` 把原函数当成 `times`，返回 `decorator`，并没有真正装饰。第一次 `hello("World")` 实际调用的是 `decorator("World")`，只是创建并返回一个 `wrapper`，函数体没有执行，所以没有打印；若再调用一次，`range(times)` 里的 `times` 是函数对象，才会抛 `TypeError`。正确写法是 `@repeat(3)`。

## 九、小结

- 参数化装饰器 = 工厂 + 装饰器 + wrapper 三层；
- 参数在装饰时求值一次；`@deco` 与 `@deco()` 语义不同；
- `None` 哨兵 + `functools.partial` 可同时支持两种写法；
- 配置复杂时用 dataclass 组织。

下一篇：[[Python 装饰器（三）类装饰器与叠加顺序|第三篇：类装饰器与叠加顺序]]。

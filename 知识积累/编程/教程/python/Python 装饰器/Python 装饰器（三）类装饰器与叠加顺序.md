---
title: Python 装饰器（三）类装饰器与叠加顺序
date: 2026-12-11
tags:
  - Python
  - 装饰器
  - 教程
  - 类装饰器
  - 面向对象
aliases:
  - 类装饰器
  - 装饰器叠加
  - 装饰器顺序
related:
  - "[[Python 装饰器/Python 装饰器（二）带参数的装饰器]]"
  - "[[Python 装饰器（四）标准库实战与避坑]]"
---

# Python 装饰器（三）类装饰器与叠加顺序

前两篇的装饰器都是函数。类也能当装饰器（实现 `__call__`），装饰器还能修饰类本身；多个装饰器叠加时，顺序直接决定语义。本篇把这些岔路走完。

## 一、用类实现装饰器

### 1. 最小实现

```python
import functools

class CountCalls:
    def __init__(self, func):
        self.func = func
        self.count = 0
        functools.update_wrapper(self, func)

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.func(*args, **kwargs)
```

- `__init__` 接收被装饰函数，这就是「装饰时刻」；
- `__call__` 让实例可调用，参数转发给原函数；
- `update_wrapper(self, func)` 把元信息复制到**实例**上。`functools.wraps` 只能用于函数，类装饰器要用 `update_wrapper`。

使用：

```python
@CountCalls
def add(a, b):
    return a + b

print(add(1, 2), add(3, 4))   # → 3 7
print(add.count)              # → 2
print(add.__name__)           # → add
```

类装饰器的优势是**状态天然可存**：`count` 在实例上，不用挤在函数属性里。

### 2. 放在方法上：还差一个 `__get__`

直接用在实例方法上会失败：

```python
class Tool:
    @CountCalls
    def run(self, x):
        return x * 2

Tool().run(3)
# TypeError: Tool.run() missing 1 required positional argument: 'x'
```

原因：普通函数是**描述符**，通过实例访问 `tool.run` 时会自动绑定 `self`。而 `CountCalls` 实例没有实现 `__get__`，访问 `tool.run` 拿到的还是同一个装饰器实例，`self` 没有被绑定，参数自然对不上。

修法是补一个描述符方法：

```python
class CountCalls:
    # __init__ / __call__ 同上

    def __get__(self, obj, objtype=None):
        if obj is None:          # 通过类访问：Tool.run
            return self
        return functools.partial(self.__call__, obj)
```

验证：

```python
class Calculator:
    @CountCalls
    def add(self, a, b):
        return a + b

calc = Calculator()
print(calc.add(1, 2), calc.add(3, 4))   # → 3 7
print(Calculator.add.count)             # → 2
print(Calculator.add.__name__)          # → add
```

注意 `Calculator.add` 拿到的是装饰器实例本身（`obj is None` 分支），所以 `.count`、`.__name__` 可读；`calc.add` 每次访问会生成新的 `partial`，但底层仍是同一个实例，计数会累加。

### 3. 类装饰器 vs 闭包装饰器

| 对比项 | 闭包装饰器 | 类装饰器 |
| --- | --- | --- |
| 状态存放 | 闭包变量 / `wrapper` 属性 | 实例属性 |
| 元信息 | `functools.wraps` | `functools.update_wrapper` |
| 用在实例方法 | 天然支持 | 需实现 `__get__` |
| 适合场景 | 短小、无状态或简单状态 | 复杂状态、需要多个方法/配置 |
| 标准库例子 | 大量 | `property`、`functools.cached_property` 等基于描述符的类 |

## 二、装饰类本身

装饰器的参数不一定是函数，也可以是类：接收类、返回类（或返回包装类）。

### 1. 注册表模式

```python
PLUGINS = {}

def register(cls):
    PLUGINS[cls.__name__.lower()] = cls
    return cls                      # 必须返回类，否则类名会变成 None

@register
class JSONPlugin:
    name = "json"

@register
class CSVPlugin:
    name = "csv"

print(sorted(PLUGINS))    # → ['csvplugin', 'jsonplugin']
```

这是插件系统、ORM 模型、路由表最常见的写法。要点是**返回原类**，类本身不变，只是被登记。

### 2. 修改或包装类

也可以在返回前动类：

```python
def add_greeting(cls):
    def greeting(self):
        return f"Hello from {type(self).__name__}"
    cls.greeting = greeting
    return cls
```

或者返回一个全新的子类来增强行为。前者简单直接，后者更干净但会改变 `type()` 结果与继承关系。

`@dataclass` 就是标准库里的类装饰器：它读取类属性、生成 `__init__` 等方法。想深挖可看 [[知识积累/编程/教程/python/python库/Python dataclasses 库|Python dataclasses 库]]。

### 3. 类装饰器也能带参数

和函数装饰器一样，加一层即可：

```python
def add_method(name):
    def decorator(cls):
        def method(self):
            return f"{name} on {type(self).__name__}"
        setattr(cls, name, method)
        return cls
    return decorator
```

注意：`__init_subclass__`（3.6+）无需装饰器就能在子类创建时做登记，适合「类注册」场景；装饰器更适合点对点的显式标记。

## 三、多个装饰器叠加

### 1. 展开规则

```python
@a
@b
def f():
    ...
```

等价于：

```python
f = a(b(f))
```

- **装饰阶段自下而上**：先 `b(f)`，再 `a(...)`；
- **调用阶段自上而下**：外层 `a` 的 wrapper 先进入，内层 `b` 后进入，原函数最后执行；返回时反向退出。

实测：

```python
def deco_a(func):
    print("装饰 a")
    def wrapper(*args, **kwargs):
        print("进入 a")
        r = func(*args, **kwargs)
        print("离开 a")
        return r
    return wrapper

def deco_b(func):
    print("装饰 b")
    def wrapper(*args, **kwargs):
        print("进入 b")
        r = func(*args, **kwargs)
        print("离开 b")
        return r
    return wrapper

@deco_a
@deco_b
def target():
    print("执行 target")

target()
```

```text
装饰 b
装饰 a
进入 a
进入 b
执行 target
离开 b
离开 a
```

用洋葱模型理解：`a` 是最外层，`b` 是内层，`target` 是芯。

### 2. 顺序决定语义

顺序不是审美问题，而是行为问题。看缓存与日志：

```python
import functools

def logged(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"  调用 {func.__name__}{args}")
        return func(*args, **kwargs)
    return wrapper

@functools.lru_cache
@logged
def f(x):
    return x * 2

@logged
@functools.lru_cache
def g(x):
    return x * 2
```

连续调用三次 `f(2)`，只打印一次 `调用 f`（缓存命中时外层直接返回）；连续调用三次 `g(2)`，每次都打印（日志在外层，缓存命中发生在内层）。实测：

```text
f(2) 三次 → 只打印 1 次
g(2) 三次 → 打印 3 次
```

所以「记录真实计算次数」和「记录请求次数」要选不同的叠加顺序。

### 3. 与 `staticmethod` / `classmethod` 叠加

```python
def upper(func):
    @functools.wraps(func)
    def wrapper(*a, **k):
        return func(*a, **k).upper()
    return wrapper

class A:
    @staticmethod
    @upper
    def name(): return "hi"

class B:
    @upper
    @staticmethod
    def name(): return "hi"

print(A.name(), B.name())   # → HI HI
```

`staticmethod` 在 3.10+ 已成为可调用对象，两种顺序都能工作。

`classmethod` 不同：

```python
class C:
    @classmethod
    @upper
    def name(cls): return "hi"

print(C.name())   # → HI

class D:
    @upper
    @classmethod
    def name(cls): return "hi"

D.name()   # TypeError: 'classmethod' object is not callable
```

`classmethod` 对象不可调用（`staticmethod` 可调用），`upper` 包在外面时拿到的是 `classmethod` 对象，调用即报错。

> [!tip] 叠加顺序建议
> `@classmethod` / `@staticmethod` 放在最外层（最靠近 `def` 的上方），普通装饰器放在它们下方。这样普通装饰器拿到的是函数，行为最可预期。

### 4. 与 `property` 叠加

`property` 必须在外层：

```python
class Good:
    @property
    @logged
    def x(self):
        return 1

class Bad:
    @logged
    @property
    def x(self):
        return 1
```

`Bad.x` 已经不是属性，而是 `logged` 返回的 wrapper；`Bad().x` 得到绑定方法（不报错），再调用 `Bad().x()` 才报 `'property' object is not callable`。setter 同理：`@x.setter` 必须紧挨着同名 getter 定义。

## 四、叠加时的常见错误

1. **顺序反了**：把「重试」放内层、「缓存」放外层，结果缓存的是失败前的空结果或异常。
2. **外层漏了 `wraps`**：多层叠加时每一层都要 `wraps`，否则最外层的签名覆盖整条链。
3. **依赖装饰时的副作用顺序**：注册、日志初始化、连接建立都发生在定义时，叠加顺序会改变它们的执行次序。
4. **类装饰器返回实例**：`@register` 忘了 `return cls`，类名变成 `None`。
5. **在方法上用无 `__get__` 的类装饰器**：报 `missing 1 required positional argument: 'x'`。

## 五、小练习

### 练习 1：让 CountCalls 支持实例方法

补上 `__get__`，验证 `Calculator.add` 能被多次调用且计数正确、`__name__` 不丢。

> [!success]- 参考答案
> ```python
> import functools
>
> class CountCalls:
>     def __init__(self, func):
>         self.func = func
>         self.count = 0
>         functools.update_wrapper(self, func)
>     def __call__(self, *args, **kwargs):
>         self.count += 1
>         return self.func(*args, **kwargs)
>     def __get__(self, obj, objtype=None):
>         if obj is None:
>             return self
>         return functools.partial(self.__call__, obj)
>
> class Calculator:
>     @CountCalls
>     def add(self, a, b):
>         return a + b
>
> calc = Calculator()
> print(calc.add(1, 2), calc.add(3, 4))   # → 3 7
> print(Calculator.add.count)             # → 2
> print(Calculator.add.__name__)          # → add
> ```

### 练习 2：预测叠加输出

```python
@deco_a
@deco_b
def target():
    print("执行 target")
```

装饰与调用分别以什么顺序打印？如果改成 `@deco_b` 在上、`@deco_a` 在下呢？

> [!success]- 参考答案
> 原顺序：装饰 `b` → 装饰 `a`；调用 进入 `a` → 进入 `b` → 执行 target → 离开 `b` → 离开 `a`。
> 交换后：装饰 `a` → 装饰 `b`；调用 进入 `b` → 进入 `a` → 执行 target → 离开 `a` → 离开 `b`。装饰总自下而上，调用总自上而下。

### 练习 3：写 `@register`

把类登记到字典，验证登记后仍能正常实例化。

> [!success]- 参考答案
> ```python
> REGISTRY = {}
>
> def register(cls):
>     REGISTRY[cls.__name__.lower()] = cls
>     return cls
>
> @register
> class User:
>     pass
>
> print(REGISTRY["user"] is User)   # → True
> print(isinstance(User(), User))   # → True
> ```

## 六、小结

- 类装饰器 = 实现 `__init__(func)` + `__call__`；方法场景加 `__get__`；元信息用 `update_wrapper`。
- 装饰器可接收类，用于注册或包装；`@dataclass` 就是类装饰器。
- 叠加展开为 `f = a(b(f))`：装饰自下而上，调用自上而下。
- 叠加顺序改变语义；`classmethod` 必须在外层。

上一篇：[[Python 装饰器/Python 装饰器（二）带参数的装饰器|第二篇：带参数的装饰器]]，下一篇：[[Python 装饰器（四）标准库实战与避坑|第四篇：标准库实战与避坑]]。

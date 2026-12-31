---
title: Python 装饰器（一）语法糖与执行时机
date: 2026-12-11
tags:
  - Python
  - 装饰器
  - 教程
  - 闭包
  - 函数式编程
aliases:
  - 装饰器原理
  - 装饰器语法糖
  - Python 装饰器基础
related:
  - "[[知识积累/编程/教程/python/Python 装饰器]]"
  - "[[Python 装饰器/Python 装饰器（二）带参数的装饰器]]"
---

# Python 装饰器（一）语法糖与执行时机

一句话：`@deco` 会把 `def f` 定义出来的函数**立即**交给 `deco`，再用返回值覆盖名字 `f`。理解这一句，80% 的「装饰器玄学」就消失了。

本篇实证三件事：

1. 装饰器在定义时执行，不在调用时执行；
2. wrapper 能调用原函数，靠的是闭包；
3. `functools.wraps` 保住原函数的元信息，不加会出什么问题。

## 一、先看现象：`@` 在定义时就执行

```python
def log_calls(func):
    print(f"[decorate] 正在装饰 {func.__name__}")
    def wrapper(*args, **kwargs):
        print(f"[call] 调用 {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_calls
def add(a, b):
    return a + b

print("[main] 函数定义完成，还没调用")
print("结果:", add(1, 2))
```

```text
[decorate] 正在装饰 add
[main] 函数定义完成，还没调用
[call] 调用 add
3
```

三行输出说明：

- `[decorate]` 在 `def add` 结束时立刻打印——**装饰器在模块导入/定义阶段就运行了**；
- `[main]` 出现在调用 `add(1, 2)` 之前，而 `[call]` 在调用时出现——**wrapper 才是调用时执行的**；
- 模块里的 `add` 已经不是原来那个函数，而是 `log_calls` 返回的 `wrapper`。原函数只被 wrapper 的闭包握着。

> [!tip] 记住这个时序
> 装饰 = 定义时的一次函数调用；调用 = 每次使用时的 wrapper 执行。两者可能相隔很久（从模块导入到第一次调用）。

## 二、语法糖的等价形式

```python
@deco
def f():
    ...
```

完全等价于：

```python
def f():
    ...
f = deco(f)
```

带参数的写法同理：

| 写法 | 等价的赋值 |
| --- | --- |
| `@deco` | `f = deco(f)` |
| `@deco()` | `f = deco()(f)` |
| `@deco(1, 2)` | `f = deco(1, 2)(f)` |
| `@a` 换行 `@b` | `f = a(b(f))` |

两个容易忽略的点：

1. **装饰器表达式先求值**：`@deco(x)` 先算 `deco(x)`，得到的结果再接收函数。
2. **名字被覆盖后，原函数不可达**（除非 wrapper 的闭包或 `__wrapped__` 还引用着它）。调试时想拿到原函数，可用 `f.__wrapped__`（见第五节）。

## 三、闭包：wrapper 为什么还能找到 `func`

`wrapper` 定义在 `log_calls` 内部，却能在装饰结束后继续使用参数 `func`，靠的是**闭包（closure）**：内层函数引用了外层函数的局部变量，Python 会把这些变量放进 cell 对象，随内层函数一起存活。

```python
def deco(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

def add(a, b):
    return a + b

w = deco(add)
print(w.__code__.co_freevars)                 # → ('func',)
print(w.__closure__[0].cell_contents is add)  # → True
```

- `co_freevars` 列出自由变量名：wrapper 里用到的 `func`；
- `__closure__` 是 cell 元组，`cell_contents` 才是真正的函数对象；
- 这就是「原函数没有丢」的底层证据。

闭包只需要掌握到「内层函数能读外层函数的局部变量」即可；装饰器里都是**只读引用**，不需要 `nonlocal`。

## 四、五步模板

```python
import functools

def my_decorator(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        # 1. 调用前：日志、计时、校验、权限……
        result = func(*args, **kwargs)   # 2. 调用原函数
        # 3. 调用后：改结果、释放资源……
        return result                     # 4. 把结果交还调用方
    return wrapper                        # 5. 用 wrapper 替换原函数
```

五个要点逐一对应五个常见错误：

1. `func` 是**被装饰的函数**，不是调用参数；
2. `*args, **kwargs` 保证任意签名都能透传；
3. `return result` 必须写，否则调用方永远拿到 `None`；
4. `return wrapper` 必须写，否则名字被替换成 `None`，一调用就 `TypeError`；
5. `functools.wraps` 不是可选项，见下一节。

## 五、`functools.wraps` 到底保住了什么

不加 `wraps` 时，被装饰函数的「身份信息」全变成 wrapper 的：

```python
import functools
import inspect

def without_wraps(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

def with_wraps(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@without_wraps
def f(x: int, y: int = 0) -> int:
    """两数相加"""
    return x + y

@with_wraps
def g(x: int, y: int = 0) -> int:
    """两数相加"""
    return x + y

print(f.__name__, "|", repr(f.__doc__), "|", inspect.signature(f))
print(g.__name__, "|", repr(g.__doc__), "|", inspect.signature(g))
```

```text
wrapper | None | (*args, **kwargs)
g | '两数相加' | (x: int, y: int = 0) -> int
```

`wraps` 复制的属性（`WRAPPER_ASSIGNMENTS`）：

| 属性 | 作用 |
| --- | --- |
| `__module__` | 函数所属模块 |
| `__name__` / `__qualname__` | 函数名与限定名，日志、调试、pickle 都依赖 |
| `__doc__` | 文档字符串，`help()` 与文档生成依赖 |
| `__annotations__` | 类型注解 |
| `__dict__` | 函数上挂的自定义属性（`update_wrapper` 会合并进来） |

另外它设置 `__wrapped__ = func`。`inspect.signature()` 默认沿着 `__wrapped__` 找到原签名，所以 `g` 的签名看起来和原函数一样；`inspect.unwrap()` 可以把装饰链一路剥到底。

> [!warning] 为什么框架特别在意这个
> Flask/FastAPI 的路由、pytest 的 fixture、`functools.singledispatch` 等都会检查函数的 `__name__`、签名或注解。少了 `wraps`，轻则文档里全是 `wrapper`，重则框架把不同函数当成同一个而互相覆盖。

## 六、常见错误

### 1. 忘记 `return wrapper`

```python
def broken(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    # 忘了 return wrapper

@broken
def f():
    return 1

f()   # TypeError: 'NoneType' object is not callable
```

### 2. 忘记 `return` 原函数的结果

```python
def broken(func):
    def wrapper(*args, **kwargs):
        func(*args, **kwargs)   # 没有 return
    return wrapper

@broken
def add(a, b):
    return a + b

print(add(1, 2))   # None
```

### 3. 忘记 `*args, **kwargs`

```python
def broken(func):
    def wrapper():
        return func()
    return wrapper

@broken
def add(a, b):
    return a + b

add(1, 2)   # TypeError: broken.<locals>.wrapper() takes 0 positional arguments but 2 were given
```

### 4. 把「装饰时」的代码误当成「调用时」

```python
def trace(func):
    print("这行在装饰时执行一次")
    def wrapper(*args, **kwargs):
        print("这行在每次调用时执行")
        return func(*args, **kwargs)
    return wrapper
```

想「每次调用都记录」，日志就必须写进 `wrapper`，不能写在装饰器主体里。

### 5. 在 wrapper 里直接改共享对象

`wrapper` 是全局唯一的一份，挂在 `wrapper` 或闭包变量上的状态会被所有调用共享。想做计数，请显式声明（如 `wrapper.calls = 0`），并在文档里写清楚它是「全局状态」。

### 6. 装饰器内部抛异常会中断导入

装饰发生在模块加载时，装饰器里抛的异常会让整个模块导入失败，而不是某次函数调用失败。装饰器里尽量只做轻量、确定的事。

## 七、小练习

### 练习 1：实现 `@count_calls`

统计函数被调用的次数，并保证 `__name__`、`__doc__` 不丢失。

> [!success]- 参考答案
> ```python
> import functools
>
> def count_calls(func):
>     @functools.wraps(func)
>     def wrapper(*args, **kwargs):
>         wrapper.calls += 1
>         return func(*args, **kwargs)
>     wrapper.calls = 0
>     return wrapper
>
> @count_calls
> def add(a, b):
>     """相加"""
>     return a + b
>
> print(add(1, 2), add(3, 4))     # → 3 7
> print(add.calls, add.__name__)  # → 2 add
> ```

### 练习 2：预测输出

```python
def trace(func):
    print("装饰", func.__name__)
    def wrapper(*args, **kwargs):
        print("调用", func.__name__)
        return func(*args, **kwargs)
    return wrapper

@trace
def say(name):
    print("Hello", name)

print("准备调用")
say("World")
```

问：实际输出顺序是什么？装饰动作发生在哪一刻？

> [!success]- 参考答案
> ```text
> 装饰 say
> 准备调用
> 调用 say
> Hello World
> ```
> `装饰 say` 在 `def say` 结束、模块执行到该行时打印；`准备调用` 在调用前；`调用 say` 与 `Hello World` 在 `say("World")` 时依次发生。

### 练习 3：修 bug

下面代码有两个缺陷，修好并说明各自会导致什么现象：

```python
def logged(func):
    def wrapper(*args, **kwargs):
        func(*args, **kwargs)
    return wrapper
```

> [!success]- 参考答案
> 缺陷一：`wrapper` 没把 `func` 的返回值交出去，调用方拿到 `None`。
> 缺陷二：没有加 `functools.wraps`，函数名、文档、签名全部丢失。
>
> ```python
> import functools
>
> def logged(func):
>     @functools.wraps(func)
>     def wrapper(*args, **kwargs):
>         result = func(*args, **kwargs)
>         return result
>     return wrapper
> ```

## 八、小结

- 装饰器 = 接收函数、返回可调用对象的函数；`@deco` 只是 `f = deco(f)`。
- 装饰在定义时执行一次；wrapper 在每次调用时执行。
- wrapper 靠闭包记住原函数。
- `functools.wraps` 负责元信息与 `__wrapped__`，几乎永远要加。

下一篇解决「装饰器想带参数怎么办」：[[Python 装饰器/Python 装饰器（二）带参数的装饰器|第二篇：带参数的装饰器]]。

相关：[[知识积累/编程/教程/python/Python 迭代器与生成器|Python 迭代器与生成器]] · [[知识积累/编程/教程/python/python库/Python dataclasses 库|Python dataclasses 库]]

---
title: Python 装饰器
date: 2026-12-11
tags:
  - Python
  - 装饰器
  - 教程
  - 索引
aliases:
  - Python 装饰器教程
  - 装饰器系列
related:
  - "[[Python 装饰器/Python 装饰器（一）语法糖与执行时机]]"
  - "[[Python 装饰器/Python 装饰器（二）带参数的装饰器]]"
  - "[[Python 装饰器/Python 装饰器（三）类装饰器与叠加顺序]]"
  - "[[Python 装饰器/Python 装饰器（四）标准库实战与避坑]]"
---

# Python 装饰器

> 装饰器 = 在不修改函数体的前提下，把一个函数替换成「套壳版本」的工具。`@deco` 只是 `f = deco(f)` 的语法糖。

这是「Python 装饰器」系列的索引页。系列写给**已经用过 `@decorator`、但说不清原理和进阶用法**的读者：不重复函数基础，直接拆开语法糖、闭包、元信息、参数化、类装饰器、叠加顺序，最后落到标准库与工程避坑。

## 四篇正文

| 篇目 | 回答的问题 | 阅读时长 |
| --- | --- | --- |
| [[Python 装饰器/Python 装饰器（一）语法糖与执行时机\|第一篇：语法糖与执行时机]] | `@` 在什么时候执行？wrapper 为什么还能找到原函数？`functools.wraps` 保住了什么？ | 15-20 分钟 |
| [[Python 装饰器/Python 装饰器（二）带参数的装饰器\|第二篇：带参数的装饰器]] | 参数怎么传进装饰器？三层嵌套为什么必须？ | 15-20 分钟 |
| [[Python 装饰器/Python 装饰器（三）类装饰器与叠加顺序\|第三篇：类装饰器与叠加顺序]] | 用类当装饰器要注意什么？多个 `@` 谁先执行？ | 15-20 分钟 |
| [[Python 装饰器/Python 装饰器（四）标准库实战与避坑\|第四篇：标准库实战与避坑]] | `property`、`lru_cache`、类型提示、async 与工程陷阱 | 20 分钟 |

## 先跑一遍再说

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

print("定义完成")
print(add(1, 2))
```

输出：

```text
[decorate] 正在装饰 add
定义完成
[call] 调用 add
3
```

三行输出把整篇文档的主线提前摊开了：**装饰发生在定义时，而不是调用时**。第一篇就从这里开始。

## 阅读顺序

按 1 → 2 → 3 → 4 读。依赖关系：

- 第一篇的闭包与 `wraps` 是后面所有内容的地基；
- 第二篇的三层嵌套会反复出现在第三、四篇；
- 第三篇的类装饰器与叠加顺序，直接决定第四篇实战代码是否踩坑。

## 系列约定

- 代码基于 **Python 3.10+** 语义，示例在 **CPython 3.14.7** 上实测；用到了 `X | Y` 联合类型、`match`、`ParamSpec`、`Concatenate`。
- 输出用 `# →` 标在代码行尾，或单独放 `text` 代码块。
- 每篇末尾有 2-3 道练习，答案折叠在 `> [!success]- 参考答案` 里，先做再展开。
- 所有示例可直接复制运行。

## 前置知识与相关笔记

- 如果对「函数是一等对象、可以当参数/返回值」还没感觉，先补 [[知识积累/编程/教程/python/Python 迭代器与生成器|Python 迭代器与生成器]]，再回来。
- 系列会反复引用 [[知识积累/编程/教程/python/python库/Python dataclasses 库|Python dataclasses 库]]（`@dataclass` 是标准库里的类装饰器）和 [[知识积累/编程/教程/python/python库/Python time 库|Python time 库]]（已有「计时装饰器」小节）。
- 学习路线定位：本系列属于 [[知识积累/编程/教程/python/Python进阶阶段学习规划表|Python进阶阶段学习规划表]] 中语言进阶部分，读完后可继续「工程化规范」里的日志与依赖注入。

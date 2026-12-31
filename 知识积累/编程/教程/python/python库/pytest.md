---
title: pytest
date: 2026-12-11
tags:
  - 编程/Python
  - 测试
  - 工程化
aliases:
  - pytest 教程
  - pytest 测试框架
related:
  - "[[单元测试]]"
  - "[[Python pyproject.toml]]"
  - "[[用 Python 搭建复杂项目]]"
  - "[[src 布局]]"
  - "[[Python Textual 库]]"
---

# pytest

pytest 是 Python 生态里默认的测试框架：用普通 `assert` 写断言（失败时能打印出具体子表达式的值）、用 fixture 做依赖注入、用 parametrize 批量生成用例，配置统一收进 `pyproject.toml`。这篇笔记按「写 → 组织 → 跑 → 配 → 避坑」的顺序整理，可以直接当速查表用。

## 核心要点

- **命名约定决定什么被测**：`test_*.py` / `*_test.py`，函数 `test_*`，类 `Test*`（且不要写 `__init__`）。
- **断言就是 `assert`**：不需要 `assertEqual` 那一套；异常用 `pytest.raises`，浮点用 `pytest.approx`。
- **fixture 用参数名注入**：`yield` 之前准备、之后清理；`conftest.py` 按目录层级自动共享。
- **参数化优先于复制粘贴**：`@pytest.mark.parametrize` 配 `ids`，失败信息才可读。
- **配置写在 `[tool.pytest.ini_options]`**（不是 `[tool.pytest]`）；`pythonpath = ["src"]` 让 [[src 布局]] 免安装即可跑测试。

## 安装与最小示例

```bash
pip install pytest
# 或：uv add --dev pytest
```

```python
# tests/test_calc.py
import pytest

from mypkg.calc import divide


def test_divide_normal():
    assert divide(6, 3) == 2


def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

```text
$ pytest
========================= test session starts ==========================
collected 2 items

tests/test_calc.py ..                                            [100%]
========================== 2 passed in 0.01s ===========================
```

## 测试发现规则

| 项目 | 默认值 | 配置键 |
| ---- | ------ | ------ |
| 文件 | `test_*.py`、`*_test.py` | `python_files` |
| 函数 | `test_*` | `python_functions` |
| 类 | `Test*`（不能有 `__init__`） | `python_classes` |
| 搜索起点 | 当前目录 / `testpaths` | `testpaths`、`norecursedirs` |

- 类里一旦定义 `__init__`，pytest 会跳过整个类——这是最常见的「测试没被收集」原因。
- `--collect-only`（缩写 `--co`）只看收集结果不执行，排查命名问题最快。
- 测试文件重名（如两个 `test_utils.py`）会让导入互相覆盖，用 `--import-mode=importlib` 或给测试目录加 `__init__.py` 区分。

## 断言

```python
import pytest

from mypkg.calc import add


def test_basic():
    assert add(1, 2) == 3


def test_exception():
    with pytest.raises(ValueError, match="不能为负"):
        parse("-1")


def test_exception_detail():
    with pytest.raises(KeyError) as excinfo:
        config["missing"]
    assert excinfo.value.args[0] == "missing"


def test_float():
    assert 0.1 + 0.2 == pytest.approx(0.3)


def test_warning():
    with pytest.warns(UserWarning, match="deprecated"):
        old_api()
```

- `match` 是正则，匹配对象是 `str(excinfo.value)`，不是子串相等。
- 断言重写只对测试模块（以及注册过的辅助模块）生效；辅助模块需要在导入前调用 `pytest.register_assert_rewrite("mypkg.helpers")`，通常写在 `conftest.py` 顶部。
- `python -O` 会删掉 `assert`，测出来全是假通过——不要用 `-O` 跑测试。

## fixture

fixture 是 pytest 的核心抽象：测试函数声明需要什么，pytest 负责构造、复用、清理。

```python
import pytest


@pytest.fixture
def db():
    conn = connect("sqlite:///:memory:")
    conn.migrate()
    yield conn          # 测试在这里执行
    conn.close()        # 无论测试成功、失败还是报错都会执行

def test_insert(db):
    db.execute("insert into t values (1)")
    assert db.count("t") == 1
```

### 作用域

| scope | 生命周期 | 典型用途 |
| ----- | -------- | -------- |
| `function`（默认） | 每个测试一次 | 绝大多数情况 |
| `class` | 每个测试类一次 | 类内共享的昂贵准备 |
| `module` | 每个测试文件一次 | 模块级资源 |
| `package` | 每个包一次 | 带 `__init__.py` 的包结构 |
| `session` | 整个测试会话一次 | 数据库容器、浏览器 |

- scope 只作用于 fixture 自身；被依赖的 fixture scope 不能小于它，否则报 `ScopeMismatch`。
- `session` 级 fixture 被多个测试修改会产生隐式耦合，能不用就不用。

### conftest.py 与共享

- `conftest.py` 不需要 import，pytest 按目录层级自动加载；上层目录的 fixture 对子目录可见。
- 常用组织：根 `conftest.py` 放 `session` 级基础设施，`tests/unit/conftest.py` 放该子目录的公共 fixture。
- 不同目录下的同名 fixture 越靠近测试文件越优先，容易踩坑，命名最好带领域前缀（`api_client` 而不是 `client`）。

### 参数化 fixture 与工厂 fixture

```python
@pytest.fixture(params=["sqlite", "postgres"])
def db(request):
    conn = connect(request.param)
    yield conn
    conn.close()


@pytest.fixture
def make_user(db):
    def _make(name="alice", **kw):
        return db.insert("user", name=name, **kw)
    return _make


def test_two_users(make_user):
    make_user("alice")
    make_user("bob")
```

- `params` 让使用该 fixture 的每个测试各跑一遍，`request.param` 取当前值。
- 测试要自己控制「造几个、怎么造」时，工厂 fixture 比参数化更灵活。

### 内置 fixture

| fixture | 用途 |
| ------- | ---- |
| `request` | 访问 `param`、`node`、`addfinalizer`、`getfixturevalue` |
| `tmp_path` | 每个测试独立的 `pathlib.Path` 临时目录 |
| `tmp_path_factory` | session 级造临时目录（`mktemp`） |
| `monkeypatch` | 临时改属性、环境变量、`sys.path`、工作目录，测试结束自动还原 |
| `capsys` / `capfd` | 捕获 Python 层 / 文件描述符层的 stdout、stderr |
| `caplog` | 捕获日志，先 `caplog.set_level(logging.INFO)` |
| `pytestconfig` | 读取 ini 配置与命令行选项 |
| `cache` | 跨运行持久化小数据（存于 `.pytest_cache`） |

### monkeypatch 与隔离

```python
def test_env(monkeypatch, tmp_path):
    monkeypatch.setenv("APP_ENV", "test")
    monkeypatch.setattr("mypkg.client.requests", FakeRequests())
    monkeypatch.chdir(tmp_path)


def test_scoped(monkeypatch):
    with monkeypatch.context() as m:
        m.setattr(time, "time", lambda: 0)
        assert time.time() == 0
```

- 优先 patch **被测模块引用到的名字**（`mypkg.client.requests`），而不是源头（`requests.get`），否则被测代码只会拿到未替换的引用。
- 用 [[依赖注入]] 把时间、随机源、外部客户端注入进来，比到处打补丁干净得多。

## 参数化

```python
import pytest


@pytest.mark.parametrize("a,b,expected", [
    pytest.param(1, 2, 3, id="small"),
    pytest.param(-1, 1, 0, id="zero-crossing"),
    pytest.param(10**6, 10**6, 2 * 10**6, id="large"),
])
def test_add(a, b, expected):
    assert a + b == expected
```

- 多个 `parametrize` 叠加会做笛卡尔积，用例数是乘积，注意别把执行时间炸掉。
- `pytest.param(..., marks=pytest.mark.xfail)` 可以只给某一条用例打标记。
- `indirect=True` 把参数喂给同名 fixture，适合参数化「fixture 的配置」而不是测试输入。
- `ids` 尽量用 ASCII：中文在部分终端和 CI 日志里会被转义成 `\uXXXX`，反而难读。

## marker 与筛选

```python
import sys

import pytest


@pytest.mark.slow
def test_big_dataset():
    ...


@pytest.mark.skipif(sys.platform == "win32", reason="依赖 fork")
def test_posix_only():
    ...


@pytest.mark.xfail(reason="已知 bug #42", strict=True)
def test_broken():
    ...
```

- `skip` / `skipif` 直接跳过；`xfail` 是预期失败，`strict=True` 时「意外通过」（XPASS）也算失败，能防止忘记摘掉标记。
- 自定义 marker 必须在配置里注册；配合 `--strict-markers`，拼错会直接报错而不是静默忽略。
- `@pytest.mark.usefixtures("db")` 用于只需要副作用、不需要返回值的 fixture。

## 运行与筛选

| 命令 | 作用 |
| ---- | ---- |
| `pytest -q` / `pytest -v` | 精简 / 详细输出 |
| `pytest -x` | 第一个失败就停 |
| `pytest --maxfail=3` | 失败 3 个后停 |
| `pytest -k "login and not slow"` | 按用例名表达式筛选 |
| `pytest -m "not integration"` | 按 marker 筛选 |
| `pytest --lf` / `pytest --ff` | 只跑上次失败 / 先跑上次失败 |
| `pytest --sw` | 逐步失败（stepwise） |
| `pytest --durations=10` | 列出最慢的 10 个用例 |
| `pytest --tb=short` | 缩短 traceback（还有 `long`/`line`/`native`/`no`） |
| `pytest -rA` | 汇总全部结果（含跳过原因） |
| `pytest -p no:cacheprovider` | 禁用 `.pytest_cache` |

并行执行需要 `pytest-xdist`：`pytest -n auto`。注意 `session` 级 fixture 会在每个 worker 各执行一次，依赖它的资源要能并行创建。

## 覆盖率

```bash
pip install pytest-cov
pytest --cov=src --cov-report=term-missing --cov-report=html
```

```toml
[tool.coverage.run]
source = ["src"]
branch = true

[tool.coverage.report]
fail_under = 80
show_missing = true
```

覆盖率是参考不是目标：核心逻辑（结算、序列化、迁移）重点覆盖，别为了数字去测 getter。整体策略见 [[单元测试]]。

## 配置

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
addopts = "-ra --strict-markers --strict-config"
markers = [
    "slow: 慢速测试",
    "integration: 依赖外部服务",
]
filterwarnings = ["error", "ignore::DeprecationWarning:第三方包.*"]
```

- 表名是 `[tool.pytest.ini_options]`，写成 `[tool.pytest]` 不生效也不报错。
- 配置文件优先级：`pytest.ini` > `pyproject.toml` > `tox.ini` > `setup.cfg`，混用时看 `pytest --co -q` 输出头部（`rootdir` 与 `configfile`）判断实际生效的是哪个。
- `filterwarnings = ["error"]` 把警告升级为错误，能提前暴露弃用 API；对无法修的第三方库用 `ignore` 定向放行。
- `pythonpath` 是 pytest 7 起提供的 ini 选项，src 布局下免去 `pip install -e .` 也能跑测试。打包相关配置见 [[Python pyproject.toml]]。

## 目录组织

```text
project/
├── src/
│   └── mypkg/
├── tests/
│   ├── conftest.py          # 公共 fixture
│   ├── unit/
│   │   ├── conftest.py
│   │   └── test_calc.py
│   └── integration/
│       └── test_api.py
└── pyproject.toml
```

- 测试目录镜像 `src` 结构，一个模块对应一个测试文件。项目整体分层见 [[用 Python 搭建复杂项目]]。
- 测试目录一般**不加** `__init__.py`：避免与 `src` 包同名冲突，也让 pytest 用 rootdir 推导导入路径；确实需要包语义时再配 `--import-mode=importlib`。

## 异步测试

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
```

```python
import pytest


@pytest.mark.asyncio
async def test_fetch():
    assert await fetch("http://example.com") is not None
```

- 需要 `pytest-asyncio`。`asyncio_mode = "auto"` 时普通 `async def` 测试也会被识别，可省略标记。
- TUI 场景见 [[Python Textual 库]]：`app.run_test()` 是异步上下文管理器，正好配合 pytest-asyncio 使用。

## CI 集成

```yaml
name: tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -e . pytest pytest-cov
      - run: pytest --cov=src --cov-report=term-missing
```

对应学习路线里的阶段见 [[Python进阶阶段学习规划表]] 3.2「测试与 CI/CD」。

## 常见坑

| 现象 | 原因 | 处理 |
| ---- | ---- | ---- |
| 用例没被收集 | 命名不符合约定，或测试类里写了 `__init__` | `pytest --co` 核对 |
| `fixture 'x' not found` | 名字拼错、`conftest.py` 层级不对 | 放到上层目录或直接定义 |
| `ScopeMismatch` | 短命 fixture 依赖了更长命的资源方向反了 | 调整 scope 或拆开 fixture |
| 单独跑过、一起跑挂 | 全局状态、`session` fixture 被就地修改 | 改函数级 fixture，或返回深拷贝 |
| 偶发失败（flaky） | 依赖真实时间、随机、网络 | 注入时钟与种子，标记为 `integration` |
| 覆盖率虚高 | 只 import 没断言 | 开 `branch = true`，看缺失行 |
| 中文 id 乱码 | 终端 / CI 编码 | `ids` 用 ASCII |
| `.pytest_cache` 被提交 | 没写 `.gitignore` | 加入忽略列表 |

## 相关笔记

- [[单元测试]] — 测试金字塔、覆盖率策略与工具选型
- [[Python pyproject.toml]] — `[tool.pytest.ini_options]`、依赖分组与打包
- [[用 Python 搭建复杂项目]] — 工程化分层与测试位置
- [[src 布局]] — 为什么测试要镜像源码
- [[依赖注入]] — 让外部依赖可替换，减少打补丁
- [[Python Textual 库]] — TUI 应用的异步测试
- [[Vitest]] — 同一套测试思路在前端的位置

## 参考来源

- [pytest 官方文档](https://docs.pytest.org/)
- [pytest-cov](https://pytest-cov.readthedocs.io/)
- [pytest-asyncio](https://pytest-asyncio.readthedocs.io/)
- [pytest-xdist](https://pytest-xdist.readthedocs.io/)

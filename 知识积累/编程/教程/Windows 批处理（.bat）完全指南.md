---
title: Windows 批处理（.bat）完全指南
date: 2026-11-29
tags:
  - 编程
  - 命令行
  - Windows
aliases:
  - bat
  - batch
  - 批处理
related:
  - "[[教程]]"
  - "[[Git入门文档]]"
---

# Windows 批处理（.bat）完全指南

一份从"能跑"到"能维护"的 Windows 批处理参考：执行模型、完整语法、常用命令、实战脚本、调试手段和踩坑清单。

> 阅读建议：第一次写就跳到**二、从零开始：第一个脚本**；卡住了再看**八、20 个高频坑**；要现成脚本就直接抄**六、实战脚本**。

## 核心要点

- `.bat` 由 `cmd.exe` **逐行**解释执行，没有编译器，也没有类型系统。
- 每一行在执行前会先做一次 `%变量%` 展开，**括号块会在进入时整体展开**——这是延迟展开 `!var!` 存在的根本原因。
- 编码、路径空格、`exit` 与 `exit /b` 的区别，是新手翻车率最高的三件事。
- 它适合做"胶水"：串命令、批量文件操作、定时任务、开机自启。复杂逻辑请交给 PowerShell 或 Python。

---

## 一、批处理是什么

### 1.1 本质

`.bat`（和 `.cmd`）是**纯文本的命令列表**，交给 `cmd.exe` 解释执行。可以把它理解成"把你在命令行里手打的命令存成文件，再按顺序重放"。

```text
你的 .bat 文件  →  cmd.exe 逐行读取  →  每行解析/展开  →  调用内建命令或外部程序
```

它没有：

- 编译器、类型检查、单元测试框架；
- 真正的函数返回值、异常、数据结构；
- 浮点数运算（`set /a` 只有 32 位整数）。

它有的：

- 极低的启动开销，双击即跑，无需任何运行时；
- 完整的环境变量、文件系统、进程、注册表、计划任务控制能力；
- 在绝大多数受管企业环境中不会被"执行策略"拦住（PowerShell 可能被 `ExecutionPolicy` 或组策略限制）。

### 1.2 `.bat` 与 `.cmd` 的区别

| 项目 | `.bat` | `.cmd` |
| ---- | ---- | ---- |
| 谁解释执行 | `cmd.exe`（在 NT 系系统上；老系统理论上可被 DOS 关联） | 只由 `cmd.exe` 执行 |
| 语法 | 完全相同 | 完全相同 |
| 建议 | 通用脚本、双击运行 | 确信只在现代 Windows 上跑时更稳 |

日常二选一即可，本文所有内容对两者都适用。

### 1.3 什么时候该用它

| 场景 | 用 bat？ |
| ---- | ---- |
| 双击运行的一键备份 / 清理 / 重命名 | ✅ 首选 |
| 开机自启、计划任务入口 | ✅ 首选 |
| 把多个 exe 按顺序串起来跑 | ✅ 合适 |
| 启动开发环境（开几个窗口跑不同服务） | ✅ 合适 |
| 解析 JSON / YAML、处理 HTTP API | ❌ 换 PowerShell 或 Python |
| 复杂字符串/日期处理、需要数据结构 | ❌ 会很痛苦 |
| 需要单元测试、可维护的工程化脚本 | ❌ 换 Python |

### 1.4 一个常被忽略的事实：执行模型

`cmd.exe` 执行批处理的过程大致是：

1. 读一行；
2. **把这一行里的 `%NAME%` 全部替换成变量值**（找不到就替换为空串）；
3. 解析命令、参数、重定向；
4. 执行；
5. 读下一行。

关键点在**第 2 步**：变量展开发生在"行级"，而不是"执行级"。所以下面这段代码不会按你想的那样工作：

```bat
set COUNT=0
for /l %%i in (1,1,3) do (
    set /a COUNT=%COUNT%+1
)
echo %COUNT%
```

输出是 `0`，不是 `3`。原因：整个 `for` 块在进入前就被展开成 `set /a COUNT=0+1` 三次，而 `echo %COUNT%` 也在解析时被替换成 `echo 0`（此时 `set` 还没执行）。

解决办法有两个，第四章详述：用 `setlocal enabledelayedexpansion` + `!COUNT!`，或者把循环体挪进子程序用 `call`。

---

## 二、从零开始：第一个脚本

### 2.1 创建步骤

1. 用记事本或 VS Code 新建文件；
2. 写入内容；
3. **另存为**，文件名必须带 `.bat` 后缀，保存类型选"所有文件"；
4. 编码选择见 2.3。

```bat
@echo off
echo Hello, World
pause
```

- `@echo off`：关闭命令回显。不加的话，每一行命令本身都会先打印出来。
- `pause`：暂停，等你按键。双击运行时没有它，窗口会一闪而过。

### 2.2 四种运行方式

| 方式 | 特点 |
| ---- | ---- |
| 双击 | 新开一个 cmd 窗口，结束后窗口立即关闭 |
| 在已打开的 cmd 里输入 `脚本名.bat` | 窗口不关，方便看输出和报错 |
| 右键 → 以管理员身份运行 | 需要写系统目录、改服务、改注册表时用 |
| 计划任务 / 开机启动 | 无控制台窗口，看不到输出，必须写日志 |

> 调试期一律在 cmd 里运行，不要双击。省下 80% 的排错时间。

### 2.3 编码：中文乱码的唯一根源

`.bat` 是纯文本，`cmd.exe` 按**当前代码页**解释其中的字节。中文 Windows 的默认代码页是 **936（GBK）**。

三种组合，只有前两种能正常工作：

| 保存编码 | 是否加 `chcp` | 结果 |
| ---- | ---- | ---- |
| ANSI / GBK | 不需要 | ✅ 本机正常。换到英文系统会乱码 |
| UTF-8 **无 BOM** | 加 `chcp 65001 >nul` | ✅ 跨系统较稳 |
| UTF-8 **带 BOM** | 任何 | ❌ 首行会多出不可见字符，常报"不是内部或外部命令" |

VS Code 里的操作：右下角点编码 → "通过编码保存" → 选 `GBK` 或 `UTF-8`。注意**不要**选 "UTF-8 with BOM"。

选择 UTF-8 方案时，脚本开头加：

```bat
@echo off
chcp 65001 >nul
```

`>nul` 是为了压掉 `Active code page: 65001` 这行提示。

**一个副作用**：`chcp 65001` 只影响当前控制台会话，而且个别老程序在 65001 下输出异常。如果脚本只是本机自用，直接用 ANSI/GBK 最省事。

### 2.4 双语系统注意

`chcp 936` 在纯英文 Windows 上可能没有中文字形，显示为方块。这是字体/区域设置问题，不是脚本问题。

---

## 三、脚本骨架与工程约定

写超过 20 行的脚本，直接用这个骨架，能避开大部分结构性问题：

```bat
@echo off
setlocal EnableExtensions EnableDelayedExpansion

rem ========== 路径基准 ==========
rem 始终以脚本所在目录为工作目录，双击/计划任务/相对路径调用都不会跑偏
cd /d "%~dp0" || (
    echo [ERROR] 无法进入脚本目录: %~dp0
    exit /b 1
)

rem ========== 配置区 ==========
set "APP_NAME=%~n0"
set "LOG=%~dp0%APP_NAME%.log"
set "RETRY=2"

rem ========== 主逻辑 ==========
call :main %*
set "RC=!errorlevel!"
call :log "退出码: !RC!"
endlocal & exit /b %RC%

rem ========== 子程序 ==========
:main
echo 开始执行 %APP_NAME%
exit /b 0

:log
>>"%LOG%" echo [%date% %time%] %~1
goto :eof
```

为什么这样写：

- `cd /d "%~dp0"`：**最重要的一行**。双击时"起始位置"不一定是脚本目录，计划任务里更是直接是 `C:\Windows\System32`。
- `set "VAR=value"` 带引号：避免值末尾的尾随空格被一起存进变量。
- `setlocal` 让变量不污染调用者的环境，`endlocal` 前用 `& exit /b` 传出退出码。
- 主逻辑包在 `:main` 里，可以让最后的 `endlocal` 在 `exit /b` 之前执行。
- 退出码那行必须写 `%RC%` 而不是 `!RC!`：`!RC!` 是执行期展开，等它展开时 `endlocal` 已经把变量销毁了，实测会变成空值、退出码恒为 0。

> 关于 `endlocal & exit /b %RC%`：`endlocal` 会销毁 `setlocal` 内定义的变量，所以退出码必须在同一行里用**解析期展开**的 `%RC%` 传递。写成 `!RC!` 是执行期展开，轮到它时变量已经没了——实测退出码会变成 0。

---

## 四、语法核心

以下所有示例都假设文件开头有 `@echo off`，需要延迟展开的段落会显式声明。

### 4.1 注释

两种写法：

```bat
rem 这是注释，前面可以有缩进
:: 这也是注释（双冒号，本质是一个无效标签）
```

| 写法 | 说明 |
| ---- | ---- |
| `rem` | 最安全，任何位置都能用 |
| `::` | 更短，但在 `(` `)` 块内、或作为 `for` 循环体第一行时，可能引发语法错误 |

**结论：写 `rem`，别用 `::`。** 省下的是几个字符，换来的是偶发的、难定位的报错。

行尾注释不能直接写 `rem`（`echo a rem b` 会把 `rem b` 也输出）。需要行尾说明就用独立一行，或 `& rem 说明`。

### 4.2 输出与交互

```bat
echo 普通输出
echo.                       rem 输出一个空行
echo off                    rem 关闭回显
echo on                     rem 打开回显（调试用）
echo 内容 >> log.txt        rem 追加到文件（注意尾随空格问题，见 8.1）
title 我的脚本              rem 改窗口标题
color 0A                    rem 黑底亮绿
cls                         rem 清屏
```

- `echo.` 输出空行是最常见的写法，但如果目录里恰好有个叫 `echo` 的文件会出问题；更稳的写法是 `echo(`。
- `echo` 后面跟 `&`、`|`、`<`、`>`、`(`、`)` 时，必须转义（见 4.9）。

暂停与等待：

```bat
pause                                  rem 按任意键继续
timeout /t 5 /nobreak                  rem 等 5 秒，忽略按键
timeout /t 5 /nobreak >nul             rem 等 5 秒且不显示倒计时
choice /c YN /m "继续吗" /t 10 /d N    rem 10 秒内选择，超时默认 N
```

> `timeout` 依赖控制台输入，在**重定向了 stdin** 或**没有控制台**（部分计划任务场景）时会立刻失败。这种场合改用 `ping -n 6 127.0.0.1 >nul` 来"睡" 5 秒。

### 4.3 变量

#### 赋值与引用

```bat
set NAME=张三              rem 不推荐：等号两边和末尾的空格都会进变量
set "NAME=张三"            rem 推荐：引号括住整个赋值，边界干净
echo %NAME%
set "NAME="                rem 删除变量
set                        rem 列出所有环境变量
set PATH                   rem 列出所有以 PATH 开头的变量
```

变量名**大小写不敏感**，`%name%` 和 `%NAME%` 是同一个。

未定义变量的行为有个差异，值得记住：

- **在 .bat 文件里**：`%UNDEFINED%` 展开为空字符串；
- **在交互式 cmd 里手打**：保留字面量 `%UNDEFINED%`。

所以脚本里 `if "%VAR%"==""` 是可行的；但在命令行测试时同样的语句会得到相反结果，别被误导。

#### 作用域

```bat
setlocal
set INSIDE=只在本次 setlocal 内有效
endlocal
echo %INSIDE%        rem 空
```

`setlocal` 保存当前环境变量快照，`endlocal` 恢复。脚本开头加一对，能防止污染调用者。需要把结果传出去：

```bat
setlocal
set /a RESULT=1+2
endlocal & set "OUT=%RESULT%"
```

`&` 后面的命令用的仍是 `endlocal` **之前**展开的值，所以能传出去。

#### 延迟展开（重点）

开启后，`!VAR!` 会在**命令执行时**而不是行解析时展开：

```bat
setlocal enabledelayedexpansion
set COUNT=0
for /l %%i in (1,1,3) do (
    set /a COUNT+=1
    echo 第 !COUNT! 次
)
echo 总计: !COUNT!
```

规则：

- `%VAR%` 仍然是"行解析时展开"，块内用它拿到的是旧值；
- `!VAR!` 是"执行时展开"，块内用它才能拿到最新值；
- 两者可以混用，但**同一行里 `%` 先展开、`!` 后展开**；
- 关闭延迟展开时，`!VAR!` 不会被展开，而是原样保留成文本——所以关掉的时候只能用 `%VAR%` 读取。

**代价**：开启延迟展开后，任何位置出现的 `!` 都会被当作变量边界。路径里带 `!` 的文件名（如 `C:\temp\a!b.txt`）会被吃掉一部分。遇到这种路径：

```bat
setlocal disabledelayedexpansion
cd /d "%~dp0"
setlocal enabledelayedexpansion
```

嵌套的 `setlocal` 会恢复前一层状态，用完 `endlocal` 回到关闭状态。

> 经验值：绝大多数脚本用不到 `!`，但一旦用了，就要留意含 `!` 的字符串。

#### 常用内建变量

| 变量 | 含义 |
| ---- | ---- |
| `%cd%` | 当前工作目录（会随 `cd` 变化） |
| `%date%` / `%time%` | 当前日期/时间，**格式随区域设置变化**，不要拿去解析 |
| `%random%` | 0–32767 的随机整数 |
| `%errorlevel%` | 上一条命令的退出码 |
| `%username%` `%computername%` | 用户名 / 计算机名 |
| `%userprofile%` `%appdata%` `%temp%` | 用户目录、漫游配置、临时目录 |
| `%windir%` `%systemroot%` `%programfiles%` | 系统路径 |
| `%os%` `%processor_architecture%` | 系统类型 / CPU 架构 |
| `%0` `%1` `%*` | 脚本名 / 第 1 个参数 / 全部参数 |
| `%~dp0` | 脚本所在目录（带尾随反斜杠） |
| `%cmdcmdline%` | 启动本脚本的完整命令行 |

`%date%` 的坑单独说：中文系统里它可能是 `2026/11/29 周六`，英文系统是 `Sat 11/29/2026`。**要时间戳就用 PowerShell 取**：

```bat
for /f %%i in ('powershell -NoProfile -Command "Get-Date -Format yyyyMMdd_HHmmss"') do set "TS=%%i"
```

### 4.4 参数

```bat
echo 脚本名: %0
echo 第一个: %1
echo 第二个: %2
echo 全部:   %*
```

- 位置参数最多到 `%9`，第 10 个以后用 `shift` 循环取，或直接用 `%*`；
- `%*` 始终是**最初传入**的全部参数，不随 `shift` 变化；
- 调用方传 `脚本.bat "带 空格 的 参数"` 时，`%1` 会**包含引号**。

所以判断参数是否为空，要先用 `%~1` 去掉引号再比较：

```bat
if "%~1"=="" (
    echo 用法: %~nx0 ^<源目录^> [目标目录]
    exit /b 1
)
```

#### `%~` 修饰符（完整表）

对 `%1` 这类参数变量，在 `%` 与数字之间插入修饰符可加工路径。也可以用在 `%%i`（`for` 变量）和 `%0` 上。

| 写法 | 结果 | 示例（参数为 `"C:\My Dir\app.exe"`） |
| ---- | ---- | ---- |
| `%~1` | 去掉外层引号 | `C:\My Dir\app.exe` |
| `%~f1` | 完整路径 | `C:\My Dir\app.exe` |
| `%~d1` | 盘符 | `C:` |
| `%~p1` | 路径（不含盘符和文件名） | `\My Dir\` |
| `%~n1` | 文件名 | `app` |
| `%~x1` | 扩展名 | `.exe` |
| `%~s1` | 短文件名（8.3） | `C:\MYDIR~1\app.exe` |
| `%~a1` | 文件属性 | `--a------` |
| `%~t1` | 修改时间 | `2026/11/29 00:02` |
| `%~z1` | 文件大小（字节） | `102400` |
| `%~dp1` | 盘符 + 路径 | `C:\My Dir\` |
| `%~nx1` | 文件名 + 扩展名 | `app.exe` |
| `%~dpnx1` | 盘符+路径+文件名+扩展名 | `C:\My Dir\app.exe` |

`%~dp0` 是最常用的组合：**脚本自身所在目录**，带结尾反斜杠，可以直接拼相对路径：

```bat
set "CONFIG=%~dp0config.ini"
```

注意它返回的是**带反斜杠的目录**，拼接时不要自己再加一个。

### 4.5 条件

#### 基本形式

```bat
if 条件 (
    命令
) else (
    命令
)
```

`else` 必须和前面的 `)` 同一行，或者紧跟在 `)` 后面；单独另起一行会报错。

#### 比较运算符

字符串比较用 `==`（区分大小写），`/i` 忽略大小写：

```bat
if "%MODE%"=="prod"  echo 生产环境
if /i "%MODE%"=="PROD" echo 生产环境（忽略大小写）
```

数值比较只能用这几个关键字（不能写 `>` `<`，会被重定向解析）：

| 运算符 | 含义 |
| ---- | ---- |
| `equ` | 等于 |
| `neq` | 不等于 |
| `lss` | 小于 |
| `leq` | 小于等于 |
| `gtr` | 大于 |
| `geq` | 大于等于 |

```bat
if %N% gtr 10 echo 大于 10
```

> `%N%` 为空时这条语句会变成 `if gtr 10`，直接语法错误。永远先用 `if not defined N` 兜底。

#### 存在性判断

```bat
if exist "文件.txt"      echo 存在
if exist "目录"          echo 存在（目录也算）
if exist "目录\"         echo 一定是目录（尾随反斜杠区分文件/目录）
if not exist "log" mkdir "log"
if defined VAR           echo 变量有值
if not defined VAR       set "VAR=默认值"
```

`if exist` 对文件和目录都返回真。要严格区分是目录，用**尾随反斜杠**这个技巧。

#### 退出码判断

```bat
if errorlevel 2         echo 大于等于 2
if errorlevel 1         echo 大于等于 1
if %errorlevel% equ 0   echo 成功
```

`if errorlevel N` 的含义是"**大于等于** N"，不是"等于 N"。所以判断成功要用 `if errorlevel 1 (`（进入失败分支）或者显式比较 `%errorlevel%`。

多个可能值时，从大到小判断：

```bat
if errorlevel 3 goto :fail3
if errorlevel 2 goto :fail2
if errorlevel 1 goto :fail1
```

`if errorlevel` 不需要延迟展开，在括号块里也能正确工作；`%errorlevel%` 在块里需要 `!errorlevel!`。

#### 组合判断

`if` 不支持 `and` / `or`。需要组合时嵌套，或用 `&&` / `||`：

```bat
if exist "a.txt" if exist "b.txt" echo 两个都有
```

### 4.6 循环

#### 遍历文件/目录

```bat
rem 当前目录下的文件
for %%f in (*.txt) do echo %%f

rem 带路径信息
for %%f in (*.txt) do echo 文件名: %%~nf 扩展名: %%~xf

rem 遍历子目录
for /d %%d in (*) do echo 目录: %%d

rem 递归遍历
for /r %%f in (*.log) do echo %%~ff

rem 递归，从指定目录开始
for /r "C:\Logs" %%f in (*.log) do echo %%~ff
```

> 在**脚本文件**里循环变量写 `%%f`；在**命令行**里手打写 `%f`。这是最容易忘的一条。

`for /r` 不保证顺序，别依赖它。

#### 计次循环

```bat
for /l %%i in (1,1,5) do echo 第 %%i 次      rem 从 1 到 5，步长 1
for /l %%i in (10,-2,0) do echo %%i          rem 10 8 6 4 2 0
```

#### 遍历列表

```bat
for %%i in (apple banana cherry) do echo %%i
for %%i in ("a b" c) do echo [%%i]           rem 带引号的元素算一个
```

列表里的元素以空格分隔，含空格的元素要用引号包住；但引号会保留在 `%%i` 里，需要用 `%%~i` 去掉。

#### 解析文本：`for /f`

这是批处理里最有用、也最容易配错的一个。

```bat
rem 逐行读取文件（保留整行，包括前导空格）
for /f "delims=" %%a in (data.txt) do echo [%%a]

rem 跳过前 2 行（通常是表头）
for /f "usebackq skip=2 delims=" %%a in ("my file.txt") do echo %%a

rem 按逗号取前两列
for /f "tokens=1,2 delims=," %%a in (data.csv) do echo 列1=%%a 列2=%%b

rem 取第二个 token，其余全部给 b
for /f "tokens=2* delims=:" %%a in (config.ini) do echo 值=%%b

rem 执行命令并解析输出
for /f "delims=" %%a in ('dir /b /a-d') do echo 文件: %%a
```

几种写法要分清：

| 写法 | 含义 |
| ---- | ---- |
| `in (file.txt)` | 读文件 |
| `in ('command')` | 执行命令，读它的标准输出 |
| `in ("字符串")` | 直接解析一个字符串 |
| 加 `usebackq` 后 | `in ("file.txt")` 读文件；`` in (`command`) `` 执行命令；`in ('字符串')` 解析字符串 |

`for /f` 的几个默认行为，全都踩过：

- **默认跳过 `;` 开头的行**（`eol` 默认是分号）。配置文件里用 `;` 注释的会"消失"。改用 `"eol=#"` 之类的自定义注释符。
- 默认 `delims` 是空格和制表符。
- 空行默认被跳过。
- 一个 `tokens` 里取值，变量会按字母顺序分配给 `%%a`、`%%b`、`%%c`……，所以 `tokens=1,3` 时拿到的顺序仍是 `%%a`、`%%b`。
- CSV 里含逗号的引号字段**不会**被正确解析，批处理不处理 CSV 引号转义。

#### 循环中修改文件

```bat
for %%f in (*.txt) do (
    ren "%%f" "%%~nf.bak"
)
```

循环变量要用 `%%~nf` 取名字部分，直接 `%%f` 包含原扩展名。

### 4.7 跳转与子程序

#### 标签与 `goto`

```bat
goto :main

:main
echo 主流程
goto :eof
```

- `goto` 到不存在的标签会报 `The system cannot find the batch label specified`，并终止脚本；
- `goto :eof` 是内建的"结束当前脚本/子程序"意思，等价于 `exit /b 0`；
- 标签名区分大小写吗？**不区分**，但习惯上保持一致。

#### `call` 调用子程序

```bat
call :greet 张三 25
echo 返回值: %errorlevel%
goto :eof

:greet
rem 子程序参数用 %1 %2 访问
echo 你好, %1, 年龄 %2
exit /b 0
```

子程序是批处理里唯一的"复用"机制：

- `call :label arg1 arg2` 跳进去，`exit /b N` 带着返回码回来；
- 子程序内 `%1` `%2` 是它的参数，`%*` 也是子程序的；
- `exit /b` 只结束子程序，不会关窗口；`exit` 会直接关掉 cmd.exe。

#### `call` 调用另一个 .bat

**这是新手最容易踩的坑之一**：直接写 `other.bat` 会把控制权完全交出去、**不再返回**。

```bat
other.bat          rem ❌ 执行完不会回来
call other.bat     rem ✅ 执行完继续
```

调用外部 `.exe` 则不需要 `call`，默认就会等待它结束。

#### `exit` 的三种形态

| 写法 | 效果 |
| ---- | ---- |
| `exit /b N` | 只退出当前批处理/子程序，返回 N。**脚本里用这个** |
| `exit N` | 退出整个 cmd.exe 进程。在交互式 cmd 里调用脚本时，会把那个窗口关掉 |
| `goto :eof` | 结束当前脚本/子程序，返回 0 |

#### 函数返回值的几种办法

批处理没有 return 值，常用三种：

```bat
rem 1) 环境变量传值（最常见）
call :add 1 2
echo 结果: %SUM%
goto :eof

:add
set /a SUM=%1+%2
exit /b 0

rem 2) 退出码传状态
call :is_admin
if errorlevel 1 echo 不是管理员

rem 3) 输出到临时变量
for /f %%i in ('call :get_name') do set "N=%%i"
```

### 4.8 重定向与管道

#### 三根管道

| 符号 | 含义 |
| ---- | ---- |
| `>` | 覆盖写入 stdout |
| `>>` | 追加写入 stdout |
| `2>` | 覆盖写入 stderr |
| `2>>` | 追加写入 stderr |
| `<` | 从文件读 stdin |
| `2>&1` | 把 stderr 合并到 stdout |

```bat
命令 > out.txt              rem 正常输出进文件
命令 2> err.txt             rem 错误进另一个文件
命令 > all.txt 2>&1         rem 正常+错误一起进文件
命令 >nul 2>&1              rem 全部丢弃
命令 < input.txt            rem 从文件读输入
```

**顺序很重要**：`> all.txt 2>&1` 是"先重定向 stdout 到文件，再把 stderr 指向当前的 stdout（即文件）"，正确。
写成 `2>&1 > all.txt` 则是"先把 stderr 指向当前 stdout（控制台），再重定向 stdout 到文件"，错误信息仍会跑到屏幕上。

#### 管道

```bat
dir /b | findstr /i ".txt"
type log.txt | more
```

管道里的每一段都在**独立的子进程**里执行，所以：

```bat
echo 1 | set /p X=
echo %X%        rem 空，set 在子进程里改的变量传不回来
```

这是硬限制，没有原生的 workaround，需要用临时文件或 `for /f` 捕获。

#### 不写临时文件做 tee

批处理没有 `tee`。要"同时显示和保存"，只能：

```bat
命令 > out.txt 2>&1
type out.txt
```

### 4.9 特殊字符与转义

`cmd.exe` 有一批元字符，出现在 `echo`、`set`、路径里时要么加引号，要么用 `^` 转义。

| 字符 | 用途 | 在 `echo` 里的写法 |
| ---- | ---- | ---- |
| `&` | 命令分隔 | `^&` |
| `\|` | 管道 | `^\|` |
| `<` `>` | 重定向 | `^<` `^>` |
| `^` | 转义符本身 | `^^` |
| `(` `)` | 命令块 | `^(` `^)` |
| `%` | 变量引用 | `%%`（脚本中） |
| `!` | 延迟展开（开启时） | 关闭延迟展开，或 `^^!` |

```bat
echo a ^& b            rem 输出 a & b
echo 进度 50%%         rem 输出 进度 50%
echo 路径: C:\a^&b     rem 含 & 的路径必须转义或加引号
echo (测试^)           rem 括号在块内尤其要小心
```

**路径优先用引号，而不是转义**：

```bat
set "P=C:\Program Files\My App\a&b.exe"
"%P%" --help           rem 引号一次解决空格和 &
```

含 `&` 的路径在 `for` 集合里也要小心，必要时改用 `dir` 输出 + `for /f`。

`%` 在 `set /a` 里表示取余，脚本中要写 `%%`：

```bat
set /a R=10%%3        rem R=1
```

### 4.10 字符串处理

批处理的内建字符串能力只有两种：**截取**和**替换**，但足够应付多数场景。

#### 截取

```bat
set "S=abcdefghij"
echo %S:~0,3%      rem abc      从第 0 位取 3 个
echo %S:~3%        rem defghij  从第 3 位到末尾
echo %S:~-3%       rem hij      最后 3 个
echo %S:~0,-3%     rem abcdefg  去掉最后 3 个
echo %S:~2,4%      rem cdef     从第 2 位取 4 个
```

索引从 0 开始，负数表示从末尾数。

#### 替换

```bat
set "S=hello world"
echo %S:world=there%      rem hello there   全部替换
echo %S: =_%              rem hello_world   去空格的小技巧
echo %S:o=%               rem hell wrld      删除所有字母 o
echo %S:*hello=X%         rem X world        从开头替换到第一个 hello（含）
```

替换**不区分大小写**。

#### 拼接与追加

```bat
set "A=foo"
set "B=%A%bar"            rem foobar
set "A=%A%;C:\bin"        rem 追加到 PATH 风格
```

#### 大小写转换

批处理**没有**原生的大小写转换。用 PowerShell：

```bat
for /f %%i in ('powershell -NoProfile -Command "'%S%'.ToUpper()"') do set "UPPER=%%i"
```

或者只处理 ASCII 字母的土办法（逐字符 `%S:a=A%` 替换 26 次），不推荐。

#### 长度与去空格

```bat
rem 去首尾空格
for /f "tokens=* delims= " %%a in ("%S%") do set "S=%%a"

rem 取长度（需要子程序循环，略，见附录）
```

### 4.11 整数运算

```bat
set /a N=1+2
set /a N+=5
set /a N=N*3
set /a R=N%%4
set /a B=N>>1
set /a C=!N!+1
```

- 全为 **32 位有符号整数**，范围约 ±21 亿，溢出会回绕；
- 支持 `+ - * /`（整除）、`%`（取余）、`&` `|` `^` `~` `<<` `>>`，以及 `+=` 等复合赋值和 `++` `--`；
- **没有浮点**。

**前导零是八进制陷阱**：

```bat
set /a X=08        rem ❌ 报错 Invalid number
set /a X=012       rem ⚠️ 等于 10（八进制）
```

`set /a` 把 `0` 开头的数字当八进制。处理日期/时间（`08`、`09`）时，先去掉前导零：

```bat
set "M=08"
set /a M=M-0     rem 仍是 8? 不行
set /a M=1%M%-100   rem 土办法：08 -> 108-100 = 8
```

更稳的做法是用 PowerShell 取日期，或让值始终不带前导零。

**浮点运算**只能借道：

```bat
for /f %%i in ('powershell -NoProfile -Command "1.5*2"') do set "R=%%i"
```

---

## 五、常用命令速查

### 5.1 文件与目录

| 命令 | 说明 |
| ---- | ---- |
| `dir /b /a-d` | 只列文件名（不含目录） |
| `dir /s /b` | 递归列出全部路径 |
| `cd /d D:\path` | 切目录并允许换盘符 |
| `pushd \\server\share` | 支持 UNC 路径（`cd` 不支持） |
| `mkdir` / `md` | 建目录，先 `if not exist` 判断 |
| `rmdir /s /q` | 递归删除目录 |
| `copy` | 单文件复制 |
| `xcopy /E /I /Y /H` | 复制目录树 |
| `robocopy` | 大文件/增量/镜像同步，见下 |
| `del /f /s /q *.tmp` | 递归强删 |
| `move` / `ren` | 移动 / 重命名 |
| `type` | 打印文件内容 |
| `more` | 分页显示 |
| `fc file1 file2` | 比较两个文件 |
| `findstr /i /n "报错" log.txt` | 搜索文本 |
| `mklink /d link target` | 创建目录符号链接（需管理员） |

**`robocopy` 返回值是个大坑**：0–7 都算"成功"，只有 **≥8 才是失败**。

```bat
robocopy "D:\src" "E:\backup" /MIR /R:2 /W:2 /NP /LOG+:"E:\backup.log"
if errorlevel 8 (
    echo 备份失败
    exit /b 1
)
```

`/MIR` 是镜像，会**删除目标端源端不存在的文件**，用之前想清楚。`/R:2` 重试 2 次，`/W:2` 间隔 2 秒——不加的话默认重试 100 万次，卡死是常态。

### 5.2 进程与系统

| 命令 | 说明 |
| ---- | ---- |
| `tasklist` | 进程列表 |
| `tasklist /fi "imagename eq chrome.exe"` | 按名称过滤 |
| `taskkill /f /im notepad.exe` | 按名称杀 |
| `taskkill /f /pid 1234 /t` | 按 PID 杀（含子进程） |
| `start "" "app.exe"` | 新窗口启动 |
| `start /wait "" "setup.exe"` | 启动并等待结束 |
| `start /b` | 不新开窗口（后台） |
| `where python` | 查找命令位置 |
| `systeminfo` | 系统信息 |
| `whoami` / `whoami /groups` | 当前用户 / 权限组 |
| `ver` | 系统版本 |
| `sc query 服务名` | 服务状态 |
| `net stop 服务名` / `net start` | 停/启服务 |
| `shutdown /r /t 60` | 定时重启 |

### 5.3 网络

| 命令 | 说明 |
| ---- | ---- |
| `ping -n 4 host` | 发 4 个包 |
| `ipconfig /all` | 网络配置 |
| `ipconfig /flushdns` | 清 DNS 缓存 |
| `netstat -ano` | 端口占用 |
| `nslookup domain` | 域名解析 |
| `curl -o file url` | 下载（Win10 1803+ 自带） |
| `bitsadmin` | 后台下载（老方法） |
| `net use Z: \\server\share /user:user pass` | 映射网络盘 |
| `netsh wlan show profiles` | 无线配置 |

### 5.4 注册表与环境变量

| 命令 | 说明 |
| ---- | ---- |
| `reg query "HKLM\..." /v Name` | 读注册表 |
| `reg add "HKCU\..." /v Name /t REG_SZ /d "值" /f` | 写注册表（`/f` 免确认） |
| `reg delete "HKCU\..." /v Name /f` | 删键值 |
| `setx VAR "值"` | 永久写用户环境变量（新窗口生效） |
| `setx VAR "值" /M` | 写系统环境变量（需管理员） |
| `set VAR=值` | 仅当前会话 |

> `setx` 的值长度上限约 1024 字符，超过会被截断；`/M` 和 `setx` 都不会影响已打开的命令行窗口。

### 5.5 计划任务

```bat
schtasks /create /tn "每日备份" /tr "\"D:\scripts\backup.bat\"" /sc daily /st 08:00 /f
schtasks /query /tn "每日备份"
schtasks /run /tn "每日备份"
schtasks /delete /tn "每日备份" /f
```

`/tr` 的值里如果路径含空格，需要转义引号，写法很别扭。更稳的做法是让计划任务调用一个**不含空格**的入口脚本，或者用 `cmd /c` 包一层。

### 5.6 其他实用

| 命令 | 说明 |
| ---- | ---- |
| `certutil -hashfile file SHA256` | 计算哈希 |
| `tar -xf a.tar.gz` | 解压（Win10 1803+ 自带 bsdtar） |
| `icacls` | 查看/修改 ACL |
| `fsutil` | 文件系统操作 |
| `attrib` | 查看/改文件属性 |
| `forfiles /p D:\logs /d -30 /c "cmd /c del @path"` | 删除 30 天前的文件 |
| `assoc .bat` | 查看扩展名关联 |

`forfiles` 是清理旧文件的正解：

```bat
forfiles /p "D:\logs" /s /m *.log /d -30 /c "cmd /c del /q @path"
```

- `/d -30` 表示"30 天前或更早"；
- `/c` 里的 `@path` 会自动带引号，不用自己加。

---

## 六、实战脚本

以下脚本都可以直接保存运行，按实际路径改一下即可。

### 6.1 一键备份（robocopy + 时间戳 + 日志）

```bat
@echo off
setlocal EnableExtensions EnableDelayedExpansion
cd /d "%~dp0"

set "SRC=D:\Projects"
set "DST=E:\Backup"
set "LOG=%~dp0backup.log"

if not exist "%SRC%\" (
    echo [ERROR] 源目录不存在: %SRC%
    >>"%LOG%" echo [%date% %time%] ERROR 源目录不存在
    exit /b 1
)

rem 生成时间戳
for /f %%i in ('powershell -NoProfile -Command "Get-Date -Format yyyyMMdd_HHmmss"') do set "TS=%%i"
set "TARGET=%DST%\%TS%"

echo 正在备份到 %TARGET%
robocopy "%SRC%" "%TARGET%" /MIR /R:2 /W:2 /NP /NDL /LOG+:"%LOG%"
set "RC=!errorlevel!"

if !RC! GEQ 8 (
    echo [ERROR] 备份失败，代码 !RC!
    >>"%LOG%" echo [%date% %time%] ERROR 代码 !RC!
    exit /b 1
)

echo [OK] 备份完成，代码 !RC!
>>"%LOG%" echo [%date% %time%] OK 代码 !RC!
exit /b 0
```

### 6.2 批量重命名

```bat
@echo off
setlocal EnableExtensions EnableDelayedExpansion
cd /d "%~dp0"

set "PREFIX=DSC_"
set /a IDX=0

for %%f in (*.jpg) do (
    set /a IDX+=1
    set "NAME=!PREFIX!!IDX!.jpg"
    ren "%%f" "!NAME!"
    echo %%~nxf  ->  !NAME!
)
echo 共处理 !IDX! 个文件
```

要点：`!IDX!` 必须用延迟展开，否则所有文件名都会是 `DSC_0.jpg`。

### 6.3 启动开发环境（多窗口）

```bat
@echo off
cd /d "%~dp0"

rem 每个服务一个窗口
start "API"    /d "%~dp0backend"   cmd /k "uvicorn main:app --reload"
start "WEB"    /d "%~dp0frontend"  cmd /k "npm run dev"
start "DB"     /d "%~dp0"          cmd /k "docker compose up"

rem 打开浏览器
timeout /t 3 >nul
start "" "http://localhost:5173"
```

`cmd /k` 让窗口在命令结束后保持打开，方便看报错。

### 6.4 带参数的 CLI 包装器

```bat
@echo off
setlocal EnableExtensions
cd /d "%~dp0"

if "%~1"=="" goto :usage
if /i "%~1"=="help" goto :usage
if /i "%~1"=="-h" goto :usage

set "MODE=%~1"
if /i not "%MODE%"=="build" if /i not "%MODE%"=="clean" (
    echo 未知模式: %MODE%
    goto :usage
)

if /i "%MODE%"=="build" (
    echo 构建中...
    call npm run build
    exit /b %errorlevel%
)

if /i "%MODE%"=="clean" (
    echo 清理中...
    if exist "dist" rmdir /s /q "dist"
    exit /b 0
)

:usage
echo 用法: %~nx0 ^<build^|clean^>
echo   build  构建项目
echo   clean  清理产物
exit /b 1
```

注意转义：`echo` 里的 `<` `>` 写成 `^<` `^>`，否则会被当重定向。

### 6.5 管理员权限自提升

```bat
@echo off
setlocal

rem 检测是否已是管理员
net session >nul 2>&1
if %errorlevel% equ 0 goto :elevated

echo 需要管理员权限，正在提升...
powershell -NoProfile -Command "Start-Process -FilePath '%~f0' -Verb RunAs"
exit /b

:elevated
cd /d "%~dp0"
echo 已以管理员身份运行
rem 这里写需要管理员权限的逻辑
pause
```

`net session` 需要管理员权限才能成功，是常见的检测手段。备选：`fsutil dirty query %systemdrive%`、`openfiles` 或 `fltmc`。

### 6.6 日志轮转 / 清理

```bat
@echo off
setlocal EnableExtensions
cd /d "%~dp0"

set "LOG=%~dp0app.log"
set "MAX=10485760"   rem 10 MB

if not exist "%LOG%" exit /b 0

for %%f in ("%LOG%") do set "SIZE=%%~zf"
if %SIZE% LSS %MAX% exit /b 0

if exist "%LOG%.1" del /q "%LOG%.1"
ren "%LOG%" "app.log.1"
echo 日志已轮转
```

只保留一份旧日志的简化版，够用。

---

## 七、调试技巧

### 7.1 让脚本自己"讲解"

去掉 `@echo off`，能看到每一条命令展开后的真实样子——包括你以为是变量、其实被展开成空的地方，这是定位"变量没生效"的最快手段。

想只观察某一段，用 `@echo on` / `@echo off` 包起来：

```bat
@echo off
... 正常逻辑 ...
@echo on
可疑的几行
@echo off
... 后续 ...
```

### 7.2 打印变量

```bat
echo [DEBUG] VAR=%VAR%
if defined VAR echo [DEBUG] 已定义，值=%VAR%
```

值为空会导致 `if %VAR%==` 语法错误，所以调试时一律加引号：`if "%VAR%"==""`。

### 7.3 定位"没有输出"

按这个顺序查：

1. 是不是双击运行的，窗口关了？改成在 cmd 里运行；
2. 有没有被 `>nul` 吞掉？
3. 前面某条命令把 `%errorlevel%` 改成非 0，导致 `&&` 后面的没执行？
4. 是不是在 `(` 块里用了 `%VAR%` 而不是 `!VAR!`？
5. 命令行里手打和脚本里跑的差异：`%%` vs `%`。

### 7.4 常见报错对照

| 报错 | 原因 | 解决 |
| ---- | ---- | ---- |
| `'xxx' 不是内部或外部命令` | 命令不存在，或 PATH 没包含；也可能是 UTF-8 BOM 污染首行 | 检查拼写、加引号、确认编码 |
| `系统找不到指定的批处理标签` | `goto`/`call` 的标签不存在 | 检查 `:label` 拼写、`goto :eof` 用法 |
| `此时不应有 xxx` | 括号/引号不配对，或 `(` 块里有特殊字符 | 逐行注释定位 |
| `无效的数字` | `set /a` 遇到 `08` 这类八进制，或变量为空 | 去前导零、先检查定义 |
| `命令语法不正确` | 重定向符号位置错、`if` 比较缺引号 | 加引号、检查 `2>&1` 顺序 |
| `拒绝访问` | 需要管理员权限或文件被占用 | 提权、关掉占用程序 |
| `输入重定向不受支持` | `timeout`/`pause` 在没有控制台时被调用 | 改用 `ping` 延时 |

---

## 八、20 个高频坑

1. **`echo x > file` 会写入尾随空格**。`>` 前的空格会被 `echo` 一起输出。写成 `>>file echo x` 或 `echo x>file`。
2. **`echo.` 有空行，但目录里若有名为 `echo` 的文件会翻车**。用 `echo(` 更稳。
3. **`%date%` / `%time%` 格式不可解析**。不同区域设置完全不同，用 PowerShell 取时间戳。
4. **`set VAR=value` 会把尾随空格存进变量**。永远用 `set "VAR=value"`。
5. **`cd` 不换盘符**。跨盘必须 `cd /d`。
6. **`cd` 不支持 UNC 路径**。用 `pushd \\server\share`。
7. **直接调用另一个 `.bat` 不会返回**。必须 `call other.bat`。
8. **`exit` 会关掉整个 cmd 窗口**。脚本里一律 `exit /b`。
9. **括号块里的 `%VAR%` 是旧值**。用 `!VAR!` + `setlocal enabledelayedexpansion`。
10. **`!` 会被延迟展开吃掉**。路径含 `!` 时临时 `disabledelayedexpansion`。
11. **`for` 的变量在脚本里要写 `%%i`**，命令行里写 `%i`。
12. **`for /f` 默认跳过 `;` 开头的行**。用 `"eol=#"` 改注释符。
13. **`for /f` 不解析 CSV 引号**。含逗号的字段会被拆开。
14. **`for` 变量在循环里被修改的文件名会失效**。先收集再处理，别边遍历边 `ren`。
15. **`if errorlevel` 是"大于等于"**，不是"等于"。
16. **`if %VAR%==x` 在变量为空时语法错误**。用 `if not defined` 或加引号。
17. **路径含空格/`&` `(` `)` 必须加引号**，这是最高频的失败原因。
18. **`robocopy` 返回码 0–7 都算成功**，`if errorlevel 8` 才判失败。
19. **`robocopy` 默认重试 100 万次**，不加 `/R:` 会卡到天荒地老。
20. **UTF-8 带 BOM 的 .bat 首行会报错**。保存为无 BOM，或直接存 ANSI。

补充三条常被忽略的：

21. 延迟展开开启时，`echo` 输出含 `!` 的文本会被吞字符。
22. `set /a` 里 `%` 要写成 `%%`（取余），否则被当成变量边界。
23. 批处理单行长度上限约 8191 字符，超长命令需要拆行或改用外部脚本。

---

## 九、进阶

### 9.1 模拟数组

```bat
setlocal enabledelayedexpansion
set "arr[0]=a"
set "arr[1]=b"
set "arr[2]=c"

for /f "tokens=2 delims==" %%i in ('set arr[') do echo %%i
```

`set arr[` 会列出所有以 `arr[` 开头的变量，再用 `delims==` 取等号右边。索引不连续时也能用，但遍历顺序是变量名排序（`arr[10]` 会排在 `arr[2]` 前面）。

### 9.2 结构化的"配置读取"

```bat
rem 读 key=value 形式的配置
for /f "tokens=1,2 delims==" %%a in (config.ini) do (
    if /i "%%a"=="host" set "HOST=%%b"
    if /i "%%a"=="port" set "PORT=%%b"
)
```

### 9.3 多脚本共享函数库

把公共子程序放 `lib.bat`，用 `call lib.bat :func args` 调用。但注意：`call` 到另一个文件的子程序时，被调用文件里的 `exit /b` 只结束子程序，不会终止调用方，行为符合预期。

### 9.4 用 `cmd /c` 收敛作用域

```bat
cmd /c "set X=1 & echo %X%"
echo %X%        rem 空
```

`cmd /c` 里是子进程，变量不回流。反过来也可以用来"隔离"副作用。

### 9.5 检测是否双击运行

```bat
echo %cmdcmdline% | find /i "%~nx0" >nul
if errorlevel 1 echo 命令行模式
```

双击时 `cmdcmdline` 里包含 `/c "脚本路径"`；在 cmd 里调用时不含。

---

## 十、什么时候不要用 bat

批处理的复杂度上限很低。看到这些信号，就该换工具：

| 信号 | 建议 |
| ---- | ---- |
| 要解析 JSON / XML / YAML | PowerShell（`ConvertFrom-Json`）或 Python |
| 要处理日期加减、格式化 | PowerShell `Get-Date` / `.AddDays()` |
| 要浮点运算 | PowerShell / Python |
| 要数据结构（字典、列表嵌套） | Python |
| 要单元测试、CI 里跑 | Python / Node |
| 脚本超过 300 行 | 拆分，或整体迁移 |

对照表：

| 能力 | bat | PowerShell | Python |
| ---- | ---- | ---- | ---- |
| 启动开销 | 极低 | 中（约几百 ms） | 中 |
| 双击即用 | ✅ | 需 `.ps1` 关联或 `.bat` 包装 | 需装解释器 |
| 受执行策略限制 | 否 | 是（可用 Bypass） | 否 |
| 数据类型 | 全字符串 | 有对象 | 有对象 |
| 错误处理 | `errorlevel` | `try/catch` | `try/except` |
| 适合 | 胶水、文件操作 | 系统管理 | 复杂逻辑 |

---

## 附录 A：速查卡

```bat
rem ---- 骨架 ----
@echo off
setlocal EnableExtensions EnableDelayedExpansion
cd /d "%~dp0"

rem ---- 变量 ----
set "V=值"
set /a N=1+2
echo %V%  !N!

rem ---- 条件 ----
if "%V%"=="值" ( ... ) else ( ... )
if exist "路径" ( ... )
if defined V ( ... )
if errorlevel 1 ( ... )

rem ---- 循环 ----
for %%f in (*.txt) do echo %%f
for /l %%i in (1,1,10) do echo %%i
for /f "delims=" %%a in (file.txt) do echo %%a
for /f "tokens=1,2 delims=," %%a in (a.csv) do echo %%a %%b

rem ---- 子程序 ----
call :func arg1
goto :eof
:func
echo %1
exit /b 0

rem ---- 重定向 ----
命令 > out.txt 2>&1
命令 >> out.txt
命令 >nul 2>&1

rem ---- 收尾 ----
endlocal & exit /b 0
```

## 附录 B：常用 `%~` 组合记忆

- `%~dp0` = 脚本的**目录**（带 `\`）
- `%~nx0` = 脚本的**文件名**（含扩展名）
- `%~f1` = 参数的**完整路径**
- `%~n1` / `%~x1` = 参数的**主名** / **扩展名**
- `%~z1` = 参数的**大小**

---

## 相关笔记

- [[教程]] —— 各类入门文档的总入口
- [[Git入门文档]] —— 另一套高频命令行工具的入门
- [[Vim入门文档]] —— 终端环境下的编辑基础
- [[编程]] —— 编程主题总入口

## 参考来源

- [cmd 命令参考（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmd)
- [Windows 命令索引（Microsoft Learn）](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy)
- [SS64：Windows CMD 命令大全](https://ss64.com/nt/)

> 具体参数以本机 `命令 /?` 的输出为准；不同 Windows 版本的内建命令存在差异。

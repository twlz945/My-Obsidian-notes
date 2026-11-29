---
title: Git 完整指令文档
date: 2026-11-08
tags:
  - Git
  - 工程化
aliases:
  - Git 命令速查
  - Git Cheat Sheet
related:
  - "[[Git]]"
  - "[[Git入门文档]]"
  - "[[架构与工程]]"
---

# Git 完整指令文档

按用途分类的 Git 命令参考。概念与操作教程见 [[Git]] 和 [[Git入门文档]]，本篇只做查询：需要时按分类找到命令，再看参数。

## 阅读说明

| 写法 | 含义 |
| ---- | ---- |
| `<path>` | 必填参数 |
| `[<path>]` | 可选参数 |
| `...` | 可接多个同类参数 |
| `A \| B` | 二选一 |
| `--[no-]xxx` | 开启 / 关闭同一开关 |

通用约定：

- 大多数命令支持 `-h` 与 `--help`，完整手册用 `git help <command>` 或 `git <command> --help`。
- `--` 之后的参数一律按路径解释，可避免文件名与分支名歧义：`git checkout -- <file>`。
- 输出过长时按 `q` 退出分页器，`git --no-pager <command>` 可禁用分页。

## 配置

### 初始设置

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global core.autocrlf true     # Windows
git config --list --show-origin           # 列出配置及其来源文件
git config --get <key>
git config --unset <key>
git config --global --edit                 # 直接编辑配置文件
```

| 范围 | 参数 | 影响 |
| ---- | ---- | ---- |
| 系统 | `--system` | 本机所有用户 |
| 全局 | `--global` | 当前用户的所有仓库 |
| 仓库 | `--local` | 当前仓库（默认） |
| 临时 | `-c key=value` | 仅本次命令，如 `git -c core.pager=cat log` |

### 常用开关

```bash
git config --global core.quotepath false       # 中文路径不显示为 \346\226\207
git config --global pull.rebase true           # git pull 默认用 rebase
git config --global fetch.prune true           # fetch 时清理已删除的远程分支
git config --global push.default simple
git config --global merge.conflictStyle zdiff3 # 冲突标记显示共同祖先
git config --global rerere.enabled true        # 记录并复用冲突解决方案
git config --global rebase.autosquash true     # rebase -i 自动整理 fixup 提交
git config --global diff.colorMoved zebra      # 高亮移动的代码块
git config --global --add safe.directory <abs-path>  # 信任非本用户的仓库目录
```

### 多身份

```bash
# ~/.gitconfig
[includeIf "gitdir:~/work/"]
    path = ~/work.gitconfig
[includeIf "gitdir:~/personal/"]
    path = ~/personal.gitconfig
```

### 别名

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"
git config --global alias.amend "commit --amend --no-edit"
```

### 帮助与版本

| 命令 | 作用 |
| ---- | ---- |
| `git help <cmd>` | 打开完整手册 |
| `git <cmd> -h` | 简短用法 |
| `git --version` | 查看版本 |
| `git version --build-options` | 编译选项（可确认 `+clipboard`、`+ssh` 等） |

## 创建与克隆

### 初始化

```bash
git init                      # 当前目录初始化
git init <dir>                # 新建目录并初始化
git init --initial-branch=main
git init --bare <repo>.git    # 裸仓库，用作服务端
git init --template=<dir>     # 使用自定义模板
```

### 克隆

```bash
git clone <url>               # 克隆到同名目录
git clone <url> <dir>         # 指定目录名
git clone --depth 1 <url>     # 浅克隆，只取最近一次提交
git clone --branch <tag|branch> <url>
git clone --recurse-submodules <url>
git clone --filter=blob:none <url>   # 部分克隆，按需下载文件内容
git clone --bare <url>               # 只取版本库，不含工作区
git clone --mirror <url>             # 镜像所有引用，用于备份
```

| 参数 | 作用 |
| ---- | ---- |
| `--bare` | 无工作区，只存版本库 |
| `--mirror` | 镜像所有引用，用于完整备份 |
| `--depth <n>` | 浅克隆深度 |
| `--single-branch` | 只取一个分支 |
| `--no-tags` | 不下载标签 |
| `--no-checkout` | 克隆但不检出工作区 |
| `--filter=blob:none` | 部分克隆，按需下载文件内容 |
| `--filter=tree:0` | 连目录树也不下载，最省流量 |
| `--filter=blob:limit=<n>` | 只取小于 n 字节的文件内容 |

> [!tip] 浅克隆后需要完整历史时：`git fetch --unshallow`；部分克隆需要缺失对象时：`git fetch --filter=blob:none`。

## 提交

### 状态、暂存与提交

```bash
git status                     # 完整状态
git status -sb                 # 精简 + 分支信息
git add <path>                 # 暂存指定文件
git add -A                     # 暂存全部改动（含删除）
git add -u                     # 只暂存已跟踪文件的改动
git add -p                     # 按块挑选暂存
git add -N <file>              # 只登记新文件，让 diff 先可见
git commit -m "message"
git commit -am "message"       # 跳过 add（仅已跟踪文件）
git commit -v                  # 在编辑器中附带 diff 供对照
git commit --amend             # 修改最近一次提交
git commit --amend --no-edit   # 保留原提交信息
git commit --fixup=<commit>    # 生成待 squash 的修正提交（配合 rebase --autosquash）
git commit --allow-empty -m "ci: trigger"
```

> [!warning] `git commit -a` 不会包含新文件；新文件必须先 `git add`。

### 差异与查看

| 命令 | 作用 |
| ---- | ---- |
| `git diff` | 工作区 vs 暂存区 |
| `git diff --staged` | 暂存区 vs 最近提交（同 `--cached`） |
| `git diff <a> <b>` | 两个提交 / 分支之间 |
| `git diff --stat` | 只显示改动统计 |
| `git diff --word-diff` | 按词对比，适合文档与长行 |
| `git show <commit>` | 查看某次提交内容 |
| `git rm <file>` | 删除并暂存 |
| `git rm --cached <file>` | 停止跟踪但保留本地文件 |
| `git mv <old> <new>` | 移动 / 重命名并暂存 |

### 提交信息约定

提交信息建议用祈使句；需要严格约定时采用 Conventional Commits 前缀：

| 前缀 | 用途 |
| ---- | ---- |
| `feat` | 新功能 |
| `fix` | 修复缺陷 |
| `docs` | 文档 |
| `style` | 格式（不影响逻辑） |
| `refactor` | 重构 |
| `perf` | 性能 |
| `test` | 测试 |
| `build` / `ci` | 构建系统与流水线 |
| `chore` | 杂务（依赖升级等） |
| `revert` | 回滚某次提交 |

## 忽略与换行符

### .gitignore 模板

```gitignore
# 依赖与构建产物
node_modules/
dist/
build/
__pycache__/
*.py[cod]
.venv/
target/
*.class
bin/
obj/

# 环境变量与密钥（保留示例文件）
.env
.env.*
!.env.example
*.pem
*.key

# 日志、缓存与本地数据
*.log
logs/
.cache/
*.sqlite
*.db

# 编辑器与操作系统文件
.vscode/
.idea/
.DS_Store
Thumbs.db
desktop.ini

# 本仓库专属临时目录
.tmp/
```

> [!warning] 不要忽略锁文件：`package-lock.json`、`pnpm-lock.yaml`、`poetry.lock`、`Cargo.lock` 是构建可复现的依据，应当提交。

### 模式语法

| 写法 | 含义 | 示例 |
| ---- | ---- | ---- |
| `#` 开头 | 注释 | `# 构建产物` |
| `pattern` | 匹配任意层级的同名文件或目录 | `*.log` 命中 `a/b/c.log` |
| `/pattern` | 锚定 `.gitignore` 所在目录 | `/build` 只匹配根下的 `build` |
| `pattern/` | 只匹配目录（及其全部内容） | `build/` |
| `*` | 任意个字符，不跨越 `/` | `*.tmp` |
| `?` | 单个字符 | `file?.txt` |
| `[abc]`、`[0-9]` | 字符集 / 范围 | `log[0-9].txt` |
| `**/foo` | 任意层级下的 `foo` | `**/node_modules` |
| `foo/**` | `foo` 下的全部内容 | `docs/**` |
| `a/**/b` | `a` 与 `b` 之间零或多层目录 | `a/**/b` |
| `!pattern` | 例外：重新包含 | `!important.log` |
| `\#`、`\!` | 转义为字面量 | `\#notes.md` |

匹配规则补充：

- 不含 `/` 的模式匹配任意深度；含 `/`（开头或中间）的模式相对于该 `.gitignore` 所在目录解释。
- `*`、`?`、`[...]` 都不跨越目录分隔符 `/`。
- `**` 只在 `/` 之间才表示「任意层」，如 `foo**bar` 中的 `**` 不具特殊含义。
- 模式末尾的空格会被忽略，需要保留时用 `\` 转义。
- 规则自上而下应用，**最后命中的规则胜出**，因此例外必须写在忽略规则之后。

### 忽略通道与优先级

| 层级 | 位置 | 是否入库 | 用途 |
| ---- | ---- | -------- | ---- |
| 仓库共享 | 各目录下的 `.gitignore` | 是 | 团队约定，随仓库分发 |
| 仓库私有 | `.git/info/exclude` | 否 | 仅本机生效，不入库 |
| 全局 | `core.excludesFile`（默认 `~/.config/git/ignore`） | 否 | 个人所有仓库通用（IDE、OS 文件） |
| 临时 | 命令行的 `--exclude=<pattern>` | 否 | 单次命令 |

优先级从高到低：

```text
命令行 --exclude  >  子目录 .gitignore  >  父目录 .gitignore  >  .git/info/exclude  >  core.excludesFile
```

```bash
git config --global core.excludesFile ~/.config/git/ignore
printf '.DS_Store\nThumbs.db\n.idea/\n.vscode/\n' >> ~/.config/git/ignore
printf 'scratch/\n*.local.md\n' >> .git/info/exclude
```

### 验证与纠错

```bash
git check-ignore -v <path>              # 命中哪条规则：文件:行号:模式:路径
git check-ignore -v --no-index <path>   # 已跟踪文件也检查
git check-ignore -v dir/                # 目录本身是否被忽略
git status --ignored -s                 # 列出被忽略项（!! 开头）
git ls-files -ci --exclude-standard    # 列出「已被跟踪但命中忽略规则」的文件
git add -f <path>                       # 强制添加被忽略的文件
git clean -fdX                          # 只删除被忽略的文件（危险）
```

已被跟踪的文件想改为忽略：

```bash
git rm --cached <file>     # 停止跟踪，文件留在磁盘；提交后从仓库移除
git commit -m "chore: stop tracking <file>"
```

> [!warning] `git rm --cached` 只是让后续提交不再包含该文件，历史提交里仍然保留内容。若误提交过密钥，必须立即作废，并用 `git filter-repo` 清洗历史。

### 常见陷阱

- 目录整体被忽略后，其内部文件无法用 `!` 找回：`build/` 再写 `!build/keep.txt` 无效；应改为 `build/*` + `!build/keep.txt`。
- 父目录被忽略时，`!` 无法重新包含其子项。
- 例外规则必须放在对应忽略规则之后（最后命中者胜）。
- Windows 上 `.gitignore` 里也要用 `/` 分隔路径，反斜杠是转义符。
- 文件名大小写：`core.ignorecase=true`（默认）时，忽略规则的匹配不区分大小写。

### .gitattributes 与换行符

```gitattributes
* text=auto              # 文本文件统一按 LF 存储，检出时按平台转换
*.sh text eol=lf         # 脚本必须 LF，否则 WSL / Linux 报错
*.bat text eol=crlf
*.cmd text eol=crlf
*.png binary             # 等价于 -text -diff -merge
*.jpg binary
*.pdf binary
*.zip binary
*.lock -diff             # 锁文件不展示大段差异
*.py diff=python         # 注册后可在 diff 中显示函数名（需配置 diff 驱动）
*.min.js linguist-generated=true
vendor/** linguist-vendored=true
docs/ export-ignore      # git archive 时排除该目录
*.psd filter=lfs diff=lfs merge=lfs -text   # Git LFS 跟踪
```

`core.autocrlf` 三态对比：

| 值 | 提交时 | 检出时 | 适用场景 |
| -- | ------ | ------ | -------- |
| `true` | CRLF → LF | LF → CRLF | 纯 Windows、不跨平台 |
| `input` | CRLF → LF | 不转换 | Windows 上写跨平台代码，编辑器存 LF |
| `false` | 不转换 | 不转换 | Linux / macOS，或团队统一 LF |

```bash
git check-attr -a <file>        # 查看某文件生效的全部属性
git ls-files --eol              # 索引与工作区各行尾（i/、w/ 前缀）
git add --renormalize .         # 按新属性重新规范化已跟踪文件
git diff --check                # 检查空白错误
```

> [!tip] 老仓库改行尾时，先改 `.gitattributes`，再 `git add --renormalize .` 并单独提交一次「规范化」，避免与功能改动混在一起。

## 分支与合并

### 分支操作

```bash
git branch                          # 本地分支
git branch -a                       # 含远程分支
git branch -vv                      # 含跟踪关系与最新提交
git branch <name>                   # 创建分支
git branch -m <old> <new>           # 重命名
git branch -d <name>                # 删除已合并分支
git branch -D <name>                # 强制删除
git branch --merged                 # 已合并到当前分支的分支
git branch --no-merged              # 未合并的分支
git switch <name>                   # 切换
git switch -c <name>                # 新建并切换
git switch -c <name> origin/<name>  # 基于远程分支新建
git switch -                        # 回到上一个分支
git switch --detach <commit>        # 检出到游离 HEAD
```

### 合并、变基与摘取

```bash
git merge <branch>                  # 合并到当前分支
git merge --no-ff <branch>          # 保留分支记录
git merge --squash <branch>         # 压成一个提交，不产生合并提交
git merge --abort                   # 放弃本次合并
git rebase <base>                   # 把当前分支提交接到 base 之后
git rebase -i HEAD~5                # 交互式整理最近 5 个提交
git rebase --continue / --abort / --skip
git cherry-pick <commit>            # 摘取单个提交
git cherry-pick <a>..<b>            # 摘取区间
git cherry-pick --no-commit <commit> # 只应用改动，不提交
```

### 交互式变基

| 指令 | 作用 |
| ---- | ---- |
| `pick` | 保留该提交 |
| `reword` | 改提交信息 |
| `edit` | 暂停以便修改内容 |
| `squash` | 合并进上一个提交并合并信息 |
| `fixup` | 合并进上一个提交并丢弃信息 |
| `drop` | 删除该提交 |
| `exec` | 执行一条 shell 命令（如跑测试） |

> [!warning] rebase 会重写提交哈希，只对尚未共享的本地分支使用。

## 撤销、暂存与标签

### 撤销与回退

```bash
git restore <file>                    # 丢弃工作区改动
git restore --staged <file>           # 取消暂存（保留改动）
git restore -s <commit> -- <file>     # 用历史版本覆盖工作区
git restore -SW <file>                # 同时覆盖暂存区与工作区
git reset <commit>                    # 移动 HEAD，保留改动在工作区（mixed）
git reset --soft <commit>             # 移动 HEAD，改动留在暂存区
git reset --hard <commit>             # 移动 HEAD，丢弃所有改动（危险）
git revert <commit>                   # 生成反向提交
git revert -m 1 <merge-commit>        # 回滚一次合并
git clean -n                          # 预演删除未跟踪文件
git clean -fd                         # 删除未跟踪文件与目录（危险）
git reflog                            # HEAD 移动记录
```

| 场景 | 推荐命令 | 是否改写历史 |
| ---- | -------- | ------------ |
| 撤销未暂存改动 | `git restore <file>` | 否 |
| 取消暂存 | `git restore --staged <file>` | 否 |
| 修改上一条提交 | `git commit --amend` | 是（仅本地） |
| 撤销已推送提交 | `git revert <commit>` | 否 |
| 丢弃最近 n 次提交 | `git reset --hard HEAD~n` | 是 |
| 找回误删提交 | `git reflog` → `git reset --hard <hash>` | — |

`git reflog` 记录 HEAD 的每次移动，默认保留 90 天，是本地误操作的兜底。

> [!warning] `git clean -fd` 删除的未跟踪文件**无法**用 reflog 找回，执行前先用 `-n` 预演；`git clean -fdX` 只清理被忽略的文件，见上文。

### 暂存

```bash
git stash                        # 暂存当前改动
git stash push -m "wip: ui"      # 带说明
git stash push -- <path>         # 只暂存指定文件
git stash -u                     # 含未跟踪文件
git stash -a                     # 含未跟踪与被忽略的文件
git stash list                   # 查看列表
git stash show -p stash@{0}      # 查看内容
git stash pop                    # 恢复并删除记录
git stash apply stash@{0}        # 恢复但保留记录
git stash drop stash@{0}         # 删除记录
git stash clear                  # 清空全部
git stash branch <name>          # 从暂存内容新建分支
```

### 标签

```bash
git tag                          # 列出标签
git tag -l "v1.*"                # 按模式过滤
git tag v1.0.0                   # 轻量标签
git tag -a v1.0.0 -m "release"   # 附注标签（推荐）
git tag -a v1.0.0 <commit>       # 给历史提交打标签
git show v1.0.0
git push origin v1.0.0           # 推送单个标签
git push origin --tags
git push --follow-tags           # 推送提交时顺带推送附注标签
git tag -d v1.0.0                # 删除本地标签
git push origin :refs/tags/v1.0.0  # 删除远程标签
```

## 远程与安全

### 远程仓库

```bash
git remote -v                              # 查看远程地址
git remote add <name> <url>                # 添加远程
git remote set-url <name> <url>            # 修改地址
git remote rename <old> <new>
git remote remove <name>
git remote show <name>                     # 远程分支与跟踪详情
git fetch <remote>                         # 下载更新，不合并
git fetch --prune                          # 同时清理已删除的远程分支
git fetch --all --tags                     # 拉取所有远程与标签
git pull                                   # fetch + merge
git pull --rebase                          # fetch + rebase，历史更线性
git push -u <remote> <branch>              # 首次推送并建立跟踪
git push                                   # 推送当前分支
git push <remote> --delete <branch>        # 删除远程分支
git push --tags                            # 推送标签
git push --force-with-lease                # 安全的强推
```

| 场景 | 命令 |
| ---- | ---- |
| 推送被拒（non-fast-forward） | `git pull --rebase` 后重新推送 |
| 本地分支跟踪远程 | `git branch -u origin/<branch>` |
| 查看未推送提交 | `git log @{u}..` |
| 查看远程默认分支 | `git remote show origin` |
| 清理失效远程引用 | `git remote prune origin` |
| 查看远程已删、本地仍在的分支 | `git fetch -p` 后 `git branch -r` |

> [!warning] `--force` 会覆盖远程历史，可能丢失他人提交；优先用 `--force-with-lease`。

### 签名提交与标签

```bash
# GPG
git config --global user.signingkey <GPG_KEY_ID>
git config --global commit.gpgsign true
git config --global tag.gpgsign true
git commit -S -m "msg"
git tag -s v1.0.0 -m "release"
git log --show-signature
git verify-commit <commit>
git verify-tag v1.0.0

# SSH 签名（Git 2.34+）
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
```

`allowed_signers` 每行格式：`邮箱 公钥`。

### 凭据管理

| 方式 | 配置 | 说明 |
| ---- | ---- | ---- |
| 内存缓存 | `git config --global credential.helper cache` | 默认 15 分钟 |
| 自定义时长 | `git config --global credential.helper 'cache --timeout=3600'` | 单位秒 |
| 明文文件 | `git config --global credential.helper store` | 写入 `~/.git-credentials`，**不安全** |
| 系统钥匙串 | `git config --global credential.helper manager` | Windows GCM；macOS 用 `osxkeychain` |

```bash
git config --list --show-origin | grep credential
printf 'protocol=https\nhost=github.com\n\n' | git credential fill    # 查看将取用的凭据
printf 'protocol=https\nhost=github.com\n\n' | git credential reject  # 清除已存凭据
```

平台已不再支持账号密码推送 Git 仓库，必须用个人访问令牌（PAT）或 SSH。

### SSH 多账号

```sshconfig
# ~/.ssh/config
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
```

```bash
git remote set-url origin git@github-work:org/repo.git
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

## 历史、搜索与补丁

### 历史查看

```bash
git log
git log --oneline --graph --decorate --all
git log -n 5                          # 最近 5 条
git log --author="Name" --since="2 weeks ago"
git log -- <path>                     # 某文件的提交历史
git log --grep="fix"                  # 按提交信息搜索
git log -p                            # 附带补丁
git log --follow -- <file>            # 跟踪重命名前的历史
git log --oneline --no-merges         # 排除合并提交
git log --merges                      # 只看合并提交
git log -L 10,20:<file>               # 逐行追踪某段代码的历史
```

```bash
git log --pretty=format:"%h %ad %an %s" --date=short
git shortlog -sn                      # 按作者统计提交数
git blame <file>                      # 逐行显示最后修改者
git blame -L 10,20 <file>             # 只看指定行范围
```

| 占位符 | 含义 |
| ------ | ---- |
| `%h` / `%H` | 短 / 完整哈希 |
| `%an` / `%ae` | 作者名 / 邮箱 |
| `%ad` / `%ar` | 作者日期 / 相对时间 |
| `%s` | 提交信息首行 |
| `%d` | 引用（分支、标签） |
| `%b` | 提交信息正文 |
| `%N` | 关联的 notes |

### 搜索与二分

```bash
git grep "TODO"                  # 在工作区搜索已跟踪文件
git grep -n "TODO" -- "*.py"     # 显示行号并限定文件
git grep -i "todo"               # 忽略大小写
git log -S "needle"              # 内容增删搜索（pickaxe）
git log -G "regex"               # 按正则匹配差异
git bisect start                 # 二分定位引入 bug 的提交
git bisect bad                   # 标记当前为坏
git bisect good <commit>         # 标记已知好提交
git bisect reset                 # 结束并回到原分支
```

`git bisect run <script>` 可自动化：脚本返回 0 视为 good，1-127 视为 bad。

### 补丁、归档与工作树

```bash
git format-patch -1 <commit>          # 导出为 .patch 邮件格式
git format-patch origin/main          # 导出本分支领先的提交
git am <file.patch>                   # 应用并保留提交信息
git am --3way <file.patch>            # 冲突时用三方合并
git apply <file.patch>                # 只应用改动，不建提交
git apply --check <file.patch>        # 预检能否应用
git archive --format=zip HEAD -o src.zip
git archive --prefix=proj-1.0/ v1.0.0 | tar -xz -C /tmp
git worktree add ../hotfix main       # 另一目录检出分支
git worktree list
git worktree remove ../hotfix
```

## 子模块与高级操作

### 子模块与子树

```bash
git submodule add <url> <path>
git submodule status
git submodule update --init --recursive
git submodule update --remote         # 跟到远程最新
git submodule foreach 'git pull'      # 批量操作
```

```bash
# 子树：把外部仓库并入子目录，不产生额外元数据
git subtree add --prefix=<dir> <url> <branch> --squash
git subtree pull --prefix=<dir> <url> <branch> --squash
git subtree push --prefix=<dir> <url> <branch>
```

> [!tip] 子模块适合「随主仓库版本锁定」的依赖；子树适合希望直接修改内部代码的场景。

### 大文件

```bash
git lfs install                         # 每台机器一次
git lfs track "*.psd"                   # 写入 .gitattributes
git lfs track "assets/**/*.mp4"
git lfs ls-files                        # 查看被 LFS 跟踪的文件
git lfs status
git lfs fetch --all
git lfs pull
git lfs migrate import --include="*.psd" --everything   # 历史迁移，改写历史
git lfs prune                           # 清理本地缓存
```

> [!warning] `git lfs migrate` 会重写历史，必须先备份并通知协作者重新克隆。

### 稀疏检出与部分克隆

```bash
# 只检出部分目录
git clone --filter=blob:none --sparse <url> <dir>
cd <dir>
git sparse-checkout init --cone
git sparse-checkout set <dir> [<dir>...]
git sparse-checkout add <dir>
git sparse-checkout list
git sparse-checkout disable

# 已有仓库补充缺失对象
git fetch --filter=blob:none
git rev-list --objects --missing=print HEAD | head
```

## 维护与排错

### 维护与性能

```bash
git gc                       # 垃圾回收，压缩对象
git gc --aggressive          # 更彻底（慢）
git fsck                     # 检查仓库完整性
git fsck --full --strict     # 更严格检查
git fsck --lost-found        # 找回丢失的对象
git count-objects -vH        # 查看对象占用
git prune                    # 清理不可达对象（先确认不要恢复）
git repack -adf              # 重新打包
git commit-graph write --reachable    # 生成提交图，加速 log / merge-base
git multi-pack-index write            # 多包索引
git maintenance start                 # 注册后台自动维护（Git 2.30+）
```

索引与文件系统加速：

```bash
git config --global core.untrackedCache true   # 缓存未跟踪文件扫描结果
git config --global core.fsmonitor true        # 内置文件监视器（Git 2.37+）
git config --global feature.manyFiles true     # 大仓库优化（Git 2.35+）
git config --global gc.auto 6700
git update-index --assume-unchanged <file>     # 临时忽略本地改动
git update-index --no-assume-unchanged <file>
git update-index --really-refresh
```

### .git 目录结构

| 路径 | 内容 |
| ---- | ---- |
| `HEAD` | 当前分支引用 |
| `config` | 仓库级配置 |
| `refs/` | 分支与标签引用 |
| `packed-refs` | 打包后的引用 |
| `objects/` | 松散对象与 pack 文件 |
| `index` | 暂存区快照 |
| `logs/` | reflog 记录 |
| `hooks/` | 钩子脚本 |
| `info/exclude` | 仓库私有忽略规则 |
| `worktrees/` | `git worktree` 的元数据 |
| `modules/` | 子模块仓库 |
| `MERGE_HEAD` 等 | 进行中操作的状态（合并、rebase、cherry-pick） |

### 钩子

钩子放在 `.git/hooks/`，去掉 `.sample` 后缀并赋予可执行权限即生效。常用：

| 钩子 | 触发时机 | 典型用途 |
| ---- | -------- | -------- |
| `pre-commit` | 提交前 | 代码格式、静态检查、单测 |
| `commit-msg` | 提交信息写好但未入库 | 校验提交信息规范 |
| `pre-push` | 推送前 | 跑完整测试 |
| `post-merge` | 合并后 | 更新依赖、生成文件 |
| `post-checkout` | 切换分支后 | 同步依赖、清理缓存 |
| `prepare-commit-msg` | 生成默认信息后 | 自动填入分支名或工单号 |

最小的 `pre-commit` 示例：

```bash
#!/bin/sh
# .git/hooks/pre-commit
set -e
black --check . || { echo "请先运行 black ."; exit 1; }
git diff --cached --check
```

团队协作中可用 `core.hooksPath` 指向版本库内的 `hooks/` 目录，避免每台机器手动配置：

```bash
git config core.hooksPath .githooks
```

> [!tip] Windows 上 Git 通过 shebang 调用解释器，可不必依赖执行位；配置 `git config core.hooksPath` 后确认 `git commit` 真的触发了钩子。

### 排错速查

| 问题 | 排查命令 |
| ---- | -------- |
| 仓库异常变大 | `git count-objects -vH` → `git gc --aggressive`；检查是否误提交大文件 |
| 提交历史错乱 | `git reflog` |
| 文件被误忽略 | `git check-ignore -v <file>` |
| 已跟踪文件意外出现在提交里 | `git ls-files -ci --exclude-standard` |
| 合并冲突状态卡住 | `git status` → `git merge --abort` |
| 分支跟踪丢失 | `git branch -vv` → `git branch -u origin/<b>` |
| 行尾整库变更 | `git ls-files --eol` |
| 错误对象 / 仓库损坏 | `git fsck --full` |

### 常见错误

| 报错 / 现象 | 原因 | 处理 |
| ----------- | ---- | ---- |
| `not a git repository` | 不在仓库目录 | `git init` 或 `cd` 到正确目录 |
| `Your local changes would be overwritten` | 有未提交改动 | `git stash` 或先提交 |
| `fatal: refusing to merge unrelated histories` | 两条独立历史 | `git pull --allow-unrelated-histories` |
| `error: pathspec did not match` | 路径或分支名写错 | 检查拼写，注意大小写 |
| `detached HEAD` | 检出了提交而非分支 | `git switch -c <new>` 或 `git switch <branch>` |
| `permission denied (publickey)` | SSH 密钥未配置 | 生成密钥并添加到平台 |
| `fatal: detected dubious ownership` | 仓库属主与当前用户不一致 | `git config --global --add safe.directory <path>` |
| `remote: Support for password authentication was removed` | 平台禁止密码推送 | 改用 PAT 或 SSH |
| `RPC failed; curl 92 HTTP/2 stream` | HTTP/2 传输大包失败 | `git config --global http.version HTTP/1.1`，必要时调大 `http.postBuffer` |
| `fatal: unable to access ... 403` | 令牌权限不足 | 检查 PAT scope 与仓库权限 |
| 中文路径显示为 `\346\226\207` | 默认转义非 ASCII 路径 | `git config --global core.quotepath false` |
| `warning: LF will be replaced by CRLF` | 换行符自动转换 | 通常无需处理；想消除就用 `.gitattributes` 统一 |
| 换行符导致整文件 diff | Windows/Linux 差异 | `git add --renormalize .` 后单独提交 |
| `index.lock` 已存在 | 上次操作异常中断 | 确认无 Git 进程后删除该文件 |
| `unable to unlink old 'file'` | 文件被编辑器/杀软占用 | 关闭占用程序后重试 |
| `fatal: ambiguous argument 'HEAD'` | 空仓库还没有提交 | 先 `git add` 并 `git commit` |
| `ssh: connect to host ... port 22: Connection timed out` | 22 端口被阻断 | 在 `~/.ssh/config` 用 `ssh.github.com:443` |
| `error: src refspec <branch> does not match any` | 分支不存在或还没有提交 | 先提交，再 `git push -u origin <branch>` |
| `fatal: The current branch <b> has no upstream branch` | 未建立跟踪关系 | `git push -u origin <b>` |
| `fatal: repository '...' not found` | 地址写错或没有权限 | `git remote -v` 核对 URL |

## 相关笔记

- [[Git]] — 概念速览与最小命令集
- [[Git入门文档]] — 从零开始的完整操作教程（含忽略规则入门与提交规范）
- [[架构与工程]] — 工程化目录导航

## 参考来源

- [Git 官方命令参考](https://git-scm.com/docs)
- [Pro Git 中文版](https://git-scm.com/book/zh/v2)
- [Pro Git：忽略文件](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%AE%B0%E5%BD%95%E6%AF%8F%E6%AC%A1%E6%9B%B4%E6%96%B0%E5%88%B0%E4%BB%93%E5%BA%93#_忽略文件)
- [gitignore 语法（gitignore.io 模板）](https://www.toptal.com/developers/gitignore)
- [gitattributes 官方文档](https://git-scm.com/docs/gitattributes)
- [Git LFS 官方文档](https://git-lfs.com/)

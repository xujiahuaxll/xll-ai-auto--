# SoulMate AI 自动开发系统 · 从零开始使用说明书

> 适用对象:**一台全新的 Windows 10/11 电脑,什么都没装过的新人**。
> 用法:从第 0 步开始,一步一步照着做,每步做完核对"✅ 怎么确认成功"再进行下一步。

## 开始前请确认你有这些

- 64 位 Windows 10(2004 版本以上)或 Windows 11,内存 ≥ 8GB,磁盘空余 ≥ 20GB
- 一个 **Claude 账号(Pro 或 Max 订阅)**,以及能正常访问 claude.ai 的网络
- 预计耗时:**1-2 小时**(大部分是下载安装等待时间)
- 🌏 国内网络下载慢/卡住:参考仓库里 `RUN-TOOLS-README.md` 的镜像加速配置(npm/pip/docker 三种都有现成方案)

## 这套系统是干什么的?

你用大白话写需求 → AI 自动写代码、自动测试 → 另一个独立的 AI 审查员检查它有没有偷懒 → 全部通过后任务自动标记完成 → 你打开浏览器亲手验收。

你只需要做三件事:**写需求、启动、验收**。中间不用管。

> 📌 范围说明:本流程适用于**管理后台网页(localhost:3000)和后端接口**的需求。涉及手机 App(soulmate_app)的需求需要额外安装 Flutter SDK,不在本说明书范围内——写需求时请避开 App 侧功能,或先咨询会 Flutter 的人。

---

# 第一部分:装软件(一次性,装完永远不用再装)

> 本部分所有命令都在**管理员 PowerShell** 里执行。
> 打开方式:按键盘 `Win` 键 → 输入 `powershell` → 右键"**以管理员身份运行**"。
> ⚠️ 每装完一个软件,**关掉 PowerShell 重新打开一次**(否则新装的命令找不到)。

## 第 0 步:两个开关(必须最先做!)

**① 允许运行脚本**(不做这步,后面装的 pnpm、claude 全都无法运行):
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
问你确认就输入 `Y` 回车。

**② 检查 winget 是否可用**:
```powershell
winget -v
```
- 显示版本号(如 `v1.x`)→ 通过,继续
- 提示"无法识别 winget"→ 打开 Microsoft Store,搜索"**应用安装程序**",点更新,完成后重开 PowerShell 再试

## 第 1 步:安装 Git(代码管理工具,自带 Git Bash)

```powershell
winget install --id Git.Git -e
```

重开 PowerShell,然后**告诉 Git 你是谁**(不做这步,后面自动开发会失败):
```powershell
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

**✅ 确认**:`git --version` 显示版本号,且 `git config --global user.email` 能回显你刚填的邮箱。

## 第 2 步:安装 Node.js(运行环境)

```powershell
winget install OpenJS.NodeJS.LTS
```

**✅ 确认**:重开 PowerShell,`node -v` 显示 `v18` 以上的版本号(当前 LTS 一般是 v22 或更新)。

## 第 3 步:安装 pnpm(前端包管理器)

```powershell
npm install -g pnpm
```

**✅ 确认**:`pnpm -v` 显示版本号。
> 若报"禁止运行脚本"→ 第 0 步的 ① 没做成功,回去重做。

## 第 4 步:安装 Python(后端运行环境)

```powershell
winget install Python.Python.3.11
```

**✅ 确认**:重开 PowerShell,`python --version` 显示 `Python 3.11.x`。

> ⚠️ 如果输入 `python` 后弹出了**微软商店**:先重开 PowerShell 再试;还不行就按 `Win` 键搜"**管理应用执行别名**",把里面 `python.exe` 和 `python3.exe` 两个开关**关掉**,再重开 PowerShell。

## 第 5 步:安装 Docker Desktop(数据库需要它)

```powershell
winget install Docker.DockerDesktop
```

装完后:
1. **从开始菜单打开 Docker Desktop**
2. 首次打开如果提示安装/启用 WSL2,一路点"是";**提示重启电脑就重启**,重启后再次打开 Docker Desktop
3. 等右下角托盘的小鲸鱼图标变成稳定状态(不再转圈)

**✅ 确认**:PowerShell 输入 `docker info`,能输出一大段信息(而不是报错)。

> ⚠️ 以后每次用这套系统前,都要先确保 Docker Desktop 是打开的(建议在 Docker 设置里勾选开机自启动)。

## 第 6 步:安装 Claude Code(AI 本体)

```powershell
npm install -g @anthropic-ai/claude-code
```

然后登录:
```powershell
claude
```
首次运行会先让你选配色(随便选),然后问登录方式——**选 "Claude account"(订阅账号)**,不要选 API key。会弹出浏览器登录,照着点完。

登录成功后,**在 Claude 对话框里做一次授权预演**(自动开发需要这个权限模式):输入 `/exit` 退出,然后执行:
```powershell
claude --dangerously-skip-permissions
```
如果弹出警告,选择**接受**;进入对话后输入 `/exit` 退出。

**✅ 确认**:`claude --version` 显示版本号。

---

# 第二部分:拿到项目并第一次跑起来

> 从这里开始,改用**普通 PowerShell**(不要用管理员的):按 `Win` 键 → 输入 `powershell` → 直接回车打开。

## 第 7 步:获取项目代码

**情况 A:别人给了你 Git 仓库地址**
```powershell
cd D:\
git clone <仓库地址> soulmate
cd D:\soulmate
```
(如果仓库是私有的,首次 clone 会弹出 GitHub 登录窗口,登录即可)

**情况 B:别人直接拷给你一个文件夹**
把文件夹放到比如 `D:\soulmate`,然后:
```powershell
cd D:\soulmate
```

**✅ 确认(两种情况都要做)**:
```powershell
git status
Test-Path scripts\ralph\gate.sh
```
第一条能正常输出分支信息、第二条输出 `True`,才算拿对了代码(输出 `False` 说明拿到的是旧版本,找给你项目的人要最新的)。git 报错的处理:
- 报 `dubious ownership` → 执行 `git config --global --add safe.directory D:/soulmate` 再试
- 报 `not a git repository` → 说明拷来的文件夹缺 `.git` 目录(常见于压缩包漏拷隐藏文件夹),找给你项目的人要完整的

> 📌 下文所有操作都默认你在**项目根目录**(能看到 `start.ps1` 这个文件的目录)。

## 第 8 步:一键启动整个系统

确认 Docker Desktop 已打开,然后:
```powershell
.\start.ps1
```

第一次运行要下载依赖,**大约 5-10 分钟**,它会自动完成:检查环境 → 启动数据库 → 装依赖 → 启动后端和管理后台 → 创建默认管理员。

**✅ 确认成功**:最后屏幕出现绿色的 `all set`,并列出访问地址。打开浏览器验证:

- 管理后台:http://localhost:3000 (账号 `admin@example.com` 密码 `Admin123!`,能登进去)
- 接口文档:http://localhost:8000/docs (能打开)

**停止系统**:`.\stop.ps1`

---

# 第三部分:日常使用(核心三步)

## 第 9 步:写需求(两种方式,推荐方式一)

### 方式一(推荐):让 AI 帮你写

在项目根目录打开 PowerShell,输入 `claude` 进入对话,然后用大白话说,例如:

> 我要加一个功能:管理后台增加一个"公告管理"页面,运营可以发布、编辑、下线公告。请把它整理成带机器可验证验收标准的用户故事,给我确认后写入 scripts/ralph/prd.json

AI 会把它整理成规范格式给你看,你回复"可以"它就写入任务列表。写完 `/exit` 退出。

### 方式二:手动编辑

用记事本打开 `scripts\ralph\prd.json`,模仿已有条目,在 `userStories` 数组末尾追加(注意上一条的 `}` 后面要有英文逗号):

```json
{
  "id": "PC-100",
  "title": "公告管理页面",
  "description": "运营可以发布、编辑、下线公告",
  "acceptanceCriteria": [
    "当运营提交新公告时,系统必须保存到数据库并返回成功",
    "当运营下线公告时,系统必须把该公告状态改为下线并写入审计日志",
    "公告列表支持分页,无数据时显示空状态占位提示",
    "Typecheck / lint passes"
  ],
  "priority": 100,
  "passes": false,
  "notes": ""
}
```

字段说明:`id` 编号不要和已有的重复 / `acceptanceCriteria` 验收标准,尽量写成"当…时,系统必须…",**内容里不要出现英文双引号** / `priority` 数字越小越先做 / `passes` 固定写 `false`(**永远不要手动改成 true**,完成与否由系统判定)。

**✅ 改完必须自检**(改坏 JSON 是最常见事故):
```powershell
node scripts/ralph/prd-tool.cjs remaining
```
能输出一个数字(待办任务数)才算改对了;报错就是 JSON 写坏了,检查引号和逗号。

## 第 10 步:启动自动开发

**启动前的两个准备**:
1. 先把系统停下来,把端口让给 AI(它干活时会自己起服务做验证):
   ```powershell
   .\stop.ps1
   ```
2. 如果你手动改过项目里的任何文件,先让改动落库(否则系统会拒绝启动并列出这些文件——这是保护你的改动不被误删):最省事的做法是进 `claude` 对话说"帮我把当前改动提交了"。

然后打开 **Git Bash**(按 `Win` 键搜 "Git Bash",黑色窗口,和 PowerShell 不是一个东西):

```bash
cd /d/soulmate          # 换成你的项目路径,注意 D:\ 要写成 /d/
bash scripts/ralph/ralph.sh 10
```

`10` 表示最多自动干 10 轮。**Pro 订阅建议每次 ≤ 10 轮**;Max 订阅可以直接跑 30 轮。撞到额度限制时系统会**自动暂停且不算任务失败**,等几小时额度窗口刷新后重跑同一条命令即可,已完成的任务不会重做。

> 📌 如果这批任务里有"浏览器页面验证"类验收标准:先 `.\start.ps1` 保持服务在线,再用 `RALPH_UI_SMOKE=1 bash scripts/ralph/ralph.sh 10` 启动,门禁会真的打开页面检查。

启动后**你就不用管了**,可以去干别的。注意:电脑不能关机、不能睡眠(设置 → 系统 → 电源 → 屏幕和睡眠 → 接通电源时睡眠改为"从不")。

屏幕上会滚动显示进度,关键行都带 `[ralph]` 前缀:

| 屏幕显示 | 意思 |
|---------|------|
| `developer agent starting on PC-100` | AI 开发员开始干这个任务 |
| `gate PASS` | 机器测试全部通过 |
| `APPROVED PC-100 — passes flipped to true` | 审查员放行,任务正式完成 ✅ |
| `REJECTED PC-100 (strike 1/3): ...` | 被打回了,下一轮会自动带着原因去修 |
| `PC-100 BLOCKED — needs human attention` | 连续失败 3 次,跳过,留给人处理 |
| `All stories pass (or are blocked)` | 全部任务处理完毕,循环结束 |
| `FATAL: ...` | 环境有问题没法开跑,按提示的命令修 |

想中途停止:在这个窗口按 `Ctrl + C`。

## 第 11 步:验收

循环结束后,**先停再启**(让新代码生效):
```powershell
.\stop.ps1
.\start.ps1
```
浏览器打开 http://localhost:3000 ,登录进去把新功能亲手点一遍。满意就收工;不满意就回到第 9 步,把问题当成新需求写进去,再跑一轮。

---

# 第四部分:出问题了怎么办

## 任务被 BLOCKED 了

1. 打开 `scripts\ralph\feedback\<任务ID>.md` 看失败原因(文件管理器里可能显示不出 `.md` 后缀,就是那个同名文件)
2. 最省事的处理:进入 `claude` 对话,说"PC-100 被 block 了,帮我看看 feedback 并处理,处理完帮我解除 block 状态"
3. 手动解除 block(不推荐,容易改坏):删掉 `scripts\ralph\feedback\` 下该任务的反馈文件;记事本打开 `scripts\ralph\prd.json`,删掉该任务的 `"blocked": true` 和 `"strikes": 3` 这两行,**并保证剩下最后一个字段的行尾没有多余的英文逗号**;然后跑自检 `node scripts/ralph/prd-tool.cjs remaining`,能输出数字才算改对,再重新跑第 10 步

## 常见报错速查

| 现象 | 解决 |
|------|------|
| `无法加载文件 ... 禁止运行脚本` | 第 0 步的 ① 没做,回去做一遍 |
| `winget: 无法识别` | 第 0 步的 ②:Microsoft Store 更新"应用安装程序" |
| Docker 报 `WSL 2 installation is incomplete` | 按弹窗链接装 WSL2 更新包,重启电脑 |
| Docker 报虚拟化/Virtualization 相关错误 | 需要进 BIOS 开启虚拟化(VT-x/SVM),搜"你的电脑型号 + 开启虚拟化" |
| `Cannot connect to the Docker daemon` | Docker Desktop 没开,打开它等鲸鱼图标稳定 |
| `端口 8000/3000/5173/5433 已被占用` | 先跑 `.\stop.ps1` 再启动;还不行就重启电脑 |
| 输入 `python` 弹出微软商店 | 见第 4 步的 ⚠️ 说明 |
| `pnpm: 无法识别` / `claude: 无法识别` | 对应软件没装好,回到第 3/6 步,装完**重开终端** |
| Git Bash 报 `$'\r': command not found` | 行尾符问题:在项目目录执行 `git config core.autocrlf input`,然后 `git checkout -- scripts/ralph/`(**注意:只写这个路径,不要写成 `.`,否则会丢掉你在其他文件里未提交的修改**),重试 |
| `Please tell me who you are`(git 报错) | 第 1 步的 git 身份没配,回去做 |
| `dubious ownership`(git 报错) | `git config --global --add safe.directory D:/soulmate`(换成你的路径) |
| claude 报 usage limit / 额度用尽 | 等额度窗口刷新(几小时),重跑第 10 步同一条命令即可 |
| `FATAL: scripts/ralph/prd.json ... not valid JSON` | prd.json 被改坏了,按第 9 步方式二的自检方法检查引号和逗号 |
| Git Bash 里找不到项目 | 路径写法:`D:\soulmate` 在 Git Bash 里是 `/d/soulmate` |
| 循环跑一半中断了(断网/误关窗口) | 直接重跑第 10 步命令,已完成的任务不会重做 |

## 各种记录去哪找

| 想看什么 | 位置 |
|---------|------|
| 每个任务的测试证据 | `scripts\ralph\evidence\<任务ID>\gate.log` |
| AI 审查员的判卷报告 | `scripts\ralph\evidence\<任务ID>\review.md` |
| AI 开发员那一轮说了什么/干了什么 | `scripts\ralph\evidence\<任务ID>\dev.log` |
| 被打回的历次尝试代码(已回滚,存档备查) | `scripts\ralph\evidence\<任务ID>\attempt-N.diff` |
| 开发历史流水账 | `scripts\ralph\progress.txt` |
| 系统运行日志 | `run-tools-logs\` 文件夹 |

---

# 附:每天的使用节奏(一张卡片)

```
早上:  打开 Docker Desktop
写需求: claude 对话说需求 → 确认 → 写入任务列表 → 自检 remaining
启动:  .\stop.ps1 → Git Bash → bash scripts/ralph/ralph.sh 10 → 去干别的
回来:  看屏幕最后几行 → .\start.ps1 → localhost:3000 亲手验收
收工:  .\stop.ps1
```

## 三条铁律(给所有使用者)

1. **永远不要手动把 prd.json 里的 `passes` 改成 `true`** —— 完成与否由测试+审查员+脚本三方判定,这是整套系统防"AI 偷懒"的根基
2. **不要动 `scripts/ralph/` 下的脚本文件** —— 它们是"考场规则",AI 和人都不该改
3. **AI 说"做完了"不算数,localhost:3000 上你亲手点过才算数**

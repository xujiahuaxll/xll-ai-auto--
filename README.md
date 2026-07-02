# Ralph Harness — 三权分立自主开发循环

> 🔰 **新人/新电脑从零开始?** 请看仓库根目录的 **`RALPH-使用说明书.md`**(无脑照做版,含全部软件安装步骤)。本文件是给已配好环境的开发者的速查版。

写代码的 AI 不能给自己判"通过"。每轮迭代四个角色接力,互相制衡:

```
脚本派活 → AI开发员实现 → 脚本跑门禁(测试/lint/build,只认退出码)
        → 独立AI审查员对抗性判卷 → 全过时由脚本翻牌 passes:true
        → 任一环节不过:失败原因写入 feedback/,下一轮先修;连挂3次标记 blocked 留给人
```

## 前置条件(一次性)

| 依赖 | 检查 | 安装 |
|------|------|------|
| Git Bash(Windows) | 装了 Git 就有 | — |
| Node ≥ 18 | `node -v` | https://nodejs.org |
| Claude Code CLI | `claude --version` | `npm i -g @anthropic-ai/claude-code` + 登录 |
| pnpm(改 pc-admin 时) | `pnpm -v` | `npm i -g pnpm` |
| Python ≥ 3.11(改 backend 时) | `python --version` | `winget install Python.Python.3.11` |
| backend/.venv(改 backend 时) | 目录存在 | 项目根目录跑一次 `.\start.ps1` |

## 日常使用(三步)

1. **写任务**:把需求整形成带机器可验证验收标准的用户故事,追加进 `scripts/ralph/prd.json`(`passes: false`)。推荐直接在 Claude Code 里说需求,用 `/prd` + `/ralph` 技能转格式,人工确认后写入。
2. **跑循环**(Git Bash):
   ```bash
   bash scripts/ralph/ralph.sh 30        # 无人值守,最多 30 轮
   RALPH_UI_SMOKE=1 bash scripts/ralph/ralph.sh 30   # 前后端服务在线时,追加 Playwright 页面冒烟门禁
   ```
3. **验收**:全绿后 `.\start.ps1` 起测试环境,浏览器 localhost:3000 亲手点一遍。

## 跑完去哪看

| 想看什么 | 位置 |
|---------|------|
| 每个故事的门禁证据 | `scripts/ralph/evidence/<故事ID>/gate.log` |
| 审查员的判卷报告 | `scripts/ralph/evidence/<故事ID>/review.md` |
| 被打回的原因 | `scripts/ralph/feedback/<故事ID>.md` |
| 跨轮次经验沉淀 | `scripts/ralph/progress.txt` 顶部 `## Codebase Patterns` |
| 被 block 的任务 | `prd.json` 里 `"blocked": true` + `"strikes": N`,人工处理后删掉这两个字段和 feedback 文件即可重跑(改完用 `node scripts/ralph/prd-tool.cjs remaining` 自检) |
| 被打回的历次尝试代码 | `scripts/ralph/evidence/<故事ID>/attempt-N.diff`(打回即回滚,diff 存档) |

## 铁律(harness 强制,不靠自觉)

- 任何 AI 会话**无权修改 prd.json / tasks/prd-pc-admin.json / harness 文件**——改了会被 git 检查抓住、自动回滚并打回
- 翻牌(`passes: true`)只由 `ralph.sh` 在"门禁全绿 + 审查员 APPROVE"后通过 `prd-tool.cjs` 执行
- 审查员只能表态不能改码,它的任何改动会被丢弃
- 验收标准写法建议用 EARS 句式:"当 <条件> 时,系统必须 <行为>"——机器和审查员都好核对

## 文件清单

```
scripts/ralph/
├── ralph.sh          # 编排循环(唯一翻牌权)
├── gate.sh           # 机器门禁(按 git diff 范围选择性跑检查)
├── prd-tool.cjs      # prd.json 的唯一写入口(next/flip/block/remaining)
├── CLAUDE.md         # 开发员 AI 的指令
├── REVIEWER.md       # 审查员 AI 的指令(对抗性判卷 + 反作弊四查)
├── hooks/block-protected-writes.cjs  # PreToolUse 钩子(可选注册到 .claude/settings.json)
├── prd.json          # 任务列表(你唯一要维护的文件)
├── progress.txt      # 追加式进度日志
├── evidence/         # 判卷证据(gitignored)
└── feedback/         # 打回反馈(gitignored)
```

## 调参

- 最大轮数:命令行第一个参数(默认 10)
- 连挂几次 block:`ralph.sh` 里 `MAX_STRIKES`(默认 3)
- 换 agent 命令(调试用):环境变量 `CLAUDE_CMD`

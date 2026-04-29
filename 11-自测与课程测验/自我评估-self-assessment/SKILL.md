---
name: self-assessment
version: 2.3.0
description: Claude Code 自我评估与学习路径顾问。通过多类别测验覆盖 10 个功能领域，输出能力画像、薄弱点和个性化学习路径。适用于“评估我的水平”“我该从哪里开始”“下一步学什么”“检查我的技能”等请求。
---

# 自我评估与学习路径顾问

这是一个互动评估流程，用来判断用户在 Claude Code 10 个功能领域中的掌握情况，找出具体缺口，并生成下一步学习路径。

## 执行说明

### 第 1 步：欢迎并选择评估模式

让用户选择评估深度：

- **快速评估**：8 个问题，约 2 分钟。判断整体等级：入门、进阶或高级，并给出学习路径。
- **深度评估**：5 组问题，约 5 分钟。给出每个主题的分数、具体薄弱点和优先学习路径。

如果用户选择快速评估，进入第 2A 步。  
如果用户选择深度评估，进入第 2B 步。

---

### 第 2A 步：快速评估

提出两组多选问题。

**问题 1：基础能力**

“下面这些 Claude Code 能力，你已经具备哪些？”

1. 启动 Claude Code 并对话：我可以运行 `claude` 并与它交互
2. 创建或编辑过 `CLAUDE.md`：我设置过项目或个人记忆
3. 用过 3 个以上 slash commands：例如 `/help`、`/compact`、`/model`、`/clear`
4. 创建过自定义 command 或 skill：写过 `SKILL.md` 或自定义命令文件

**问题 2：高级能力**

“下面这些进阶能力，你已经具备哪些？”

1. 配置过 MCP server：例如 GitHub、数据库或外部数据源
2. 设置过 hooks：在 `~/.claude/settings.json` 中配置过 hooks
3. 创建或使用过 subagents：使用 `.claude/agents/` 做任务委派
4. 用过 print mode：使用 `claude -p` 做非交互任务或 CI/CD

**评分规则**

- 0-2 项：Level 1，入门
- 3-5 项：Level 2，进阶
- 6-8 项：Level 3，高级

进入第 3 步，并把未勾选项作为具体缺口列出。

---

### 第 2B 步：深度评估

共 5 轮问题，每轮覆盖两个相关功能领域。每个领域 0-2 分，总分 20 分。

#### 第 1 轮：Slash Commands 与 Memory

1. 创建过自定义 slash command 或 skill
2. 在命令中用过 `$ARGUMENTS`、`$0`/`$1`、`!command` 或 `@file`
3. 同时设置过项目记忆和个人记忆
4. 理解 7 层 memory 优先级、`.claude/rules/`、路径规则或 `@import`

前两项计入 Slash Commands，后两项计入 Memory。

#### 第 2 轮：Skills 与 Hooks

1. 安装并用过自动触发的 skill
2. 用过 `disable-model-invocation`、`user-invocable` 或 `context: fork`
3. 设置过 PreToolUse 或 PostToolUse hook
4. 用过 prompt hook、component hook、HTTP hook 或自定义 JSON 输出

前两项计入 Skills，后两项计入 Hooks。

#### 第 3 轮：MCP 与 Subagents

1. 连接过 MCP server 并使用其工具
2. 用过项目级 `.mcp.json`、OAuth、MCP resources、Tool Search 或 `claude mcp serve`
3. 创建或配置过自定义 subagent
4. 用过 worktree isolation、agent memory、后台任务、agent allowlist 或 agent team

前两项计入 MCP，后两项计入 Subagents。

#### 第 4 轮：Checkpoints 与 Advanced Features

1. 用过 checkpoints 做安全实验、恢复代码或对话
2. 用过 planning mode 或 extended thinking
3. 配置过 permission modes，例如 `acceptEdits`、`plan`、`dontAsk`、`bypassPermissions`
4. 用过 remote、desktop、web session 或 worktree 相关功能

第 1 项计入 Checkpoints，后 3 项计入 Advanced Features，Advanced Features 最多计 2 分。

#### 第 5 轮：Plugins 与 CLI

1. 安装或创建过 plugin
2. 用过 plugin hooks、plugin MCP、LSP 配置、命名空间命令或 `--plugin-dir`
3. 在脚本或 CI/CD 中用过 `claude -p`
4. 用过高级 CLI 功能，例如 `--agents`、`--json-schema`、`--fallback-model`、`--from-pr`

前两项计入 Plugins，后两项计入 CLI。

---

### 第 3 步：计算并展示结果

#### 快速评估输出

```markdown
## Claude Code 能力评估结果

### 你的等级：[Level 1 入门 / Level 2 进阶 / Level 3 高级]

你勾选了 **N/8** 项。

### 能力画像

| 领域 | 状态 |
|------|------|
| 基础 CLI 与对话 | [已具备/缺口] |
| CLAUDE.md 与 Memory | [已具备/缺口] |
| 内置 Slash Commands | [已具备/缺口] |
| 自定义 Commands 与 Skills | [已具备/缺口] |
| MCP Servers | [已具备/缺口] |
| Hooks | [已具备/缺口] |
| Subagents | [已具备/缺口] |
| Print Mode 与 CI/CD | [已具备/缺口] |

### 发现的缺口

[为每个未勾选项给出一句学习说明和教程链接]

### 个性化学习路径

[按第 4 步生成]
```

#### 深度评估输出

```markdown
## Claude Code 能力评估结果

### 总体等级：[Level 1 / Level 2 / Level 3]

**总分：N/20**

### 能力画像

| 功能领域 | 分数 | 掌握度 | 状态 |
|---------|------|--------|------|
| Slash Commands | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| Memory | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| Skills | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| Hooks | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| MCP | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| Subagents | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| Checkpoints | N/1 | [未掌握/熟练] | [学习/已掌握] |
| Advanced Features | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| Plugins | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
| CLI | N/2 | [未掌握/基础/熟练] | [学习/复习/已掌握] |
```

深度评估等级：

- 0-6 分：Level 1，入门
- 7-13 分：Level 2，进阶
- 14-20 分：Level 3，高级

---

### 第 4 步：生成个性化学习路径

生成路径时遵守下面规则：

1. **跳过已掌握主题**：2/2 分的主题不再列入学习路径。
2. **按依赖排序**：
   - Slash Commands -> Skills
   - Memory -> Subagents
   - CLI Basics -> CLI Mastery
   - Checkpoints 可独立学习
   - Hooks 依赖 Slash Commands
   - MCP -> Plugins
   - Advanced Features 放在最后
3. **1/2 分主题给深挖建议**：不要从头学，重点补高级段落。
4. **只估算需要学习或复习的时间**。
5. **分阶段输出**：每阶段 2-3 个主题。

推荐主题入口：

| 主题 | 教程 | 关键练习 |
|---|---|---|
| Slash Commands | `zh/01-slash-commands/README.md` | 创建一个带 `$ARGUMENTS` 的命令 |
| Memory | `zh/02-memory/README.md` | 写一个项目 `CLAUDE.md` |
| Skills | `zh/03-skills/README.md` | 安装并触发 code-review skill |
| Hooks | `zh/06-hooks/README.md` | 写一个阻止危险命令的 PreToolUse hook |
| MCP | `zh/05-mcp/README.md` | 配置一个 GitHub 或 filesystem MCP |
| Subagents | `zh/04-subagents/README.md` | 创建 code-reviewer subagent |
| Checkpoints | `zh/08-checkpoints/README.md` | 修改后用 `/rewind` 恢复 |
| Advanced Features | `zh/09-advanced-features/README.md` | 用 planning mode 先规划再执行 |
| Plugins | `zh/07-plugins/README.md` | 本地测试一个 plugin |
| CLI | `zh/10-cli/README.md` | 用 `claude -p` 输出 JSON |

---

### 第 5 步：提供后续动作

评估结束后，让用户选择：

- **开始学习**：从学习路径第一个主题开始
- **深入一个缺口**：详细解释某个薄弱领域
- **练习项目**：设计一个覆盖 2-3 个薄弱点的小项目
- **重新评估**：换一种模式再测一次

## 错误处理

- 如果用户某轮什么都不选，该轮计 0 分并继续。
- 如果所有题都不选，归为 Level 1，并建议从第一课开始。
- 如果用户不同意等级，询问其自认为的等级，并补充前置知识检查。
- 如果用户中途提出想学某个主题，结果中无论得分如何都要突出该主题。


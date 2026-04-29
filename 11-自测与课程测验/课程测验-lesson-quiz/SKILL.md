---
name: lesson-quiz
version: 1.0.0
description: Claude Code 课程级互动测验。针对 01-10 任一课程，用 8-10 道题测试概念和实操理解，适用于“考我 hooks”“测试第 3 课”“MCP 练习题”“我理解 skills 了吗”等请求。
---

# 课程测验

这个 skill 用于测试用户对某一课 Claude Code 教程的理解，提供逐题反馈，并指出应该复习哪些章节。

## 执行说明

### 第 1 步：确定课程

如果用户提供了课程参数，例如 `/lesson-quiz hooks` 或 `/lesson-quiz 03`，按下面规则映射到课程目录：

- `01`、`slash-commands`、`commands` -> `01-slash-commands`
- `02`、`memory` -> `02-memory`
- `03`、`skills` -> `03-skills`
- `04`、`subagents`、`agents` -> `04-subagents`
- `05`、`mcp` -> `05-mcp`
- `06`、`hooks` -> `06-hooks`
- `07`、`plugins` -> `07-plugins`
- `08`、`checkpoints`、`checkpoint` -> `08-checkpoints`
- `09`、`advanced`、`advanced-features` -> `09-advanced-features`
- `10`、`cli` -> `10-cli`

如果没有参数，让用户选择课程：

第一组：

1. Slash Commands（01）：自定义命令、skills、frontmatter、参数
2. Memory（02）：`CLAUDE.md`、memory 层级、规则、auto memory
3. Skills（03）：渐进披露、自动调用、`SKILL.md`
4. Subagents（04）：任务委派、agent 配置、隔离

第二组：

1. MCP（05）：外部集成、transport、servers、tool search
2. Hooks（06）：事件自动化、PreToolUse、退出码、JSON I/O
3. Plugins（07）：可打包方案、marketplace、`plugin.json`
4. 更多课程：Checkpoints、Advanced Features、CLI

第三组：

1. Checkpoints（08）：rewind、restore、安全实验
2. Advanced Features（09）：planning、permissions、print mode、thinking
3. CLI Reference（10）：flags、output format、脚本化、pipe

### 第 2 步：读取课程内容

读取对应课程的 `README.md`，并结合 `references/question-bank.md` 中该课程的中文题库出题。

### 第 3 步：确认测验时机

询问用户现在属于哪个阶段：

1. **课前预习测试**：还没读课程，先看已有基础
2. **学习中检查**：读了一部分，想确认理解
3. **课后掌握验证**：已经学完，想确认是否掌握

这个信息会影响结果反馈的措辞。

### 第 4 步：分轮出题

从题库中选 10 道题，分 5 轮提问，每轮 2 题。每题 3-4 个选项。记录用户答案。

每题应包含：

- `question`：题目
- `options`：选项
- `correct`：正确答案
- `explanation`：解释
- `category`：概念题或实操题

### 第 5 步：评分并展示结果

每题 1 分，总分 10 分。

等级：

- 9-10：已掌握
- 7-8：熟练
- 5-6：发展中
- 3-4：入门
- 0-2：还未开始

输出格式：

```markdown
## 课程测验结果：[课程名]

**得分：N/10** — [等级]
**测验时机**：[课前 / 课中 / 课后]
**题型拆分**：概念题答对 N，道实操题答对 N

### 逐题结果

| # | 类型 | 题目摘要 | 你的答案 | 结果 |
|---|------|----------|----------|------|
| 1 | 概念 | ... | ... | 正确/错误 |

### 错题复习

**Q[N]：[完整题目]**
- 你的答案：[用户答案]
- 正确答案：[正确选项]
- 解释：[为什么正确]
- 复习：[课程 README 中的具体章节]

### 建议下一步

[根据分数和测验时机给出建议]
```

时机提示：

- 课前：把分数作为基线，学习时重点看错题主题。
- 课中：7 分以上说明进展不错；4-6 分建议先复习错题；低于 4 分建议从开头再读。
- 课后：9-10 分可以进入下一课；7-8 分复习错题后再测；低于 7 分建议重新学习对应章节。

### 第 6 步：提供后续动作

测验结束后询问：

1. 重新测这一课
2. 测另一课
3. 解释我错过的主题
4. 结束

如果用户要解释错题，读取相关课程 README 的对应章节，并用例子说明。

## 错误处理

- 参数不匹配课程时，列出可用课程并让用户选择。
- 用户中途退出时，展示已答题的部分结果。
- 课程 README 不存在时，提示检查仓库结构。

## 触发示例

应该触发：

- “考我 hooks”
- “lesson quiz”
- “测试第 3 课”
- “MCP 练习题”
- “我理解 skills 了吗”
- “考我 checkpoints”
- “CLI 我掌握得怎么样”

不应该触发：

- “评估我的整体水平”：应使用 self-assessment
- “解释 hooks”
- “创建一个 hook”
- “代码 review”


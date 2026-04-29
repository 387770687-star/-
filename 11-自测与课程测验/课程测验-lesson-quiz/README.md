# 课程测验

> 用 8-10 道互动题检查你对某个 Claude Code 课程的理解，给出逐题反馈和针对性复习建议。

## 亮点

- 每课 10 道题，混合概念理解和实际应用
- 覆盖 10 个课程：01-Slash Commands 到 10-CLI
- 支持三种时机：课前预习测试、学习中检查、课后掌握验证
- 每题给出正确答案、解释和复习方向
- 错题会指向具体章节
- 题库位于 `references/question-bank.md`

## 什么时候使用

| 你可以这样说 | Skill 会做什么 |
|---|---|
| “考我 hooks” | 运行第 06 课 Hooks 的 10 题测验 |
| “lesson quiz 03” | 测试第 03 课 Skills |
| “我理解 MCP 了吗” | 评估第 05 课 MCP 掌握情况 |
| “来个练习测验” | 让你选择课程，然后开始测验 |

## 工作方式

```mermaid
graph TD
    A["选择课程"] --> B["选择时机：课前/课中/课后"]
    B --> C["分 5 轮回答 10 道题"]
    C --> D["评分并给出反馈"]
    style A fill:#4CAF50,color:#fff
    style D fill:#2196F3,color:#fff
```

## 使用方式

```text
/lesson-quiz [lesson-name-or-number]
```

示例：

```text
/lesson-quiz hooks
/lesson-quiz 03
/lesson-quiz advanced-features
/lesson-quiz
```

## 输出内容

### 分数报告

- 总分 10 分，并给出等级：已掌握 / 熟练 / 发展中 / 入门
- 按题型拆分：概念题和实操题

### 逐题反馈

每道错题都会显示：

- 你的答案和正确答案
- 正确答案为什么对
- 应该回看哪一节

### 按学习时机给建议

- **课前**：建立基线，告诉你学习时该重点关注哪里
- **课中**：指出已经理解的内容和需要回看的内容
- **课后**：验证是否掌握，或指出最后几个缺口

## 资源

| 路径 | 说明 |
|---|---|
| `references/question-bank.md` | 10 门课的中文题库索引、答案、解释和复习提示 |


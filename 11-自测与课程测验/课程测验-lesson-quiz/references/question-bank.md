# 课程测验题库（中文版）

每课 10 题。每道题包含：题型、问题、选项、正确答案、解释和复习章节。

> 说明：这份中文题库用于学习和复习，结构与英文题库对应。题目覆盖 10 个模块的核心知识点。

---

## Lesson 01：Slash Commands

1. **概念题**：Claude Code 中 slash command 的四种类型是什么？  
   选项：A) 内置命令、skills、plugin commands、MCP prompts | B) 内置、自定义、hook 命令、API prompts | C) system、user、plugin、terminal commands | D) core、extension、macro、script commands  
   正确答案：A。解释：Claude Code 支持内置命令、`SKILL.md` skill、带命名空间的 plugin command，以及 MCP prompt。

2. **实操题**：如何把用户输入的全部参数传给 skill？  
   选项：A) `${args}` | B) `$ARGUMENTS` | C) `$@` | D) `$INPUT`  
   正确答案：B。解释：`$ARGUMENTS` 表示命令名后面的全部文本；位置参数可用 `$0`、`$1` 等。

3. **概念题**：同名 skill 和旧式 command 同时存在时，谁优先？  
   选项：A) 旧式 command | B) skill | C) 先创建的 | D) Claude 让用户选择  
   正确答案：B。解释：skill 优先于 `.claude/commands/name.md` 旧式命令。

4. **实操题**：如何把实时 shell 输出注入 skill prompt？  
   选项：A) `$(command)` | B) `!`command`` | C) `@shell:command` | D) `{command}`  
   正确答案：B。解释：`!`command`` 会先运行命令，再把输出注入 prompt。

5. **概念题**：`disable-model-invocation: true` 的作用是什么？  
   选项：A) 禁止 skill 运行 | B) 只允许用户手动调用，Claude 不能自动调用 | C) 从帮助菜单隐藏 | D) 关闭 AI 处理  
   正确答案：B。解释：适合部署等有副作用的命令。

6. **实操题**：想让 skill 只能被 Claude 自动调用、从用户 `/` 菜单隐藏，应设置什么？  
   选项：A) `disable-model-invocation: true` | B) `user-invocable: false` | C) `hidden: true` | D) `auto-only: true`  
   正确答案：B。解释：`user-invocable: false` 隐藏用户入口，但保留模型自动调用。

7. **实操题**：新建名为 `deploy` 的 skill，正确目录结构是什么？  
   选项：A) `.claude/commands/deploy.md` | B) `.claude/skills/deploy/SKILL.md` | C) `.claude/skills/deploy.md` | D) `.claude/deploy/SKILL.md`  
   正确答案：B。解释：skill 是目录加 `SKILL.md`。

8. **概念题**：plugin command 如何避免命名冲突？  
   选项：A) 使用 `plugin-name:command-name` 命名空间 | B) 使用 `.plugin` 后缀 | C) 加 `p/` 前缀 | D) 自动覆盖用户命令  
   正确答案：A。解释：例如 `/pr-review:check-security`。

9. **实操题**：限制 skill 可用工具，应使用哪个 frontmatter 字段？  
   选项：A) `tools` | B) `allowed-tools` | C) `permissions` | D) `restrict-tools`  
   正确答案：B。解释：`allowed-tools` 用于限定可调用工具。

10. **概念题**：skill 中的 `@file` 语法用于什么？  
    选项：A) 导入另一个 skill | B) 引用文件并把内容纳入 prompt | C) 创建软链接 | D) 设置权限  
    正确答案：B。解释：适合引入模板、规范或上下文文件。

## Lesson 02：Memory

1. **概念题**：Claude Code memory 层级有几层，哪层优先级最高？  
   正确答案：7 层，Managed Policy 最高。解释：优先级从受管策略向下传递。

2. **实操题**：对话中如何快速添加一条记忆规则？  
   正确答案：用 `#` 前缀，例如 `# always use TypeScript`。解释：Claude 会询问保存到哪个 memory 层级。

3. **概念题**：`CLAUDE.md` 中 `@path/to/file` 递归导入最大深度是多少？  
   正确答案：5 层。解释：防止无限递归。

4. **实操题**：如何让规则只作用于 `src/api/`？  
   正确答案：在 `.claude/rules/*.md` 的 YAML frontmatter 中添加 `paths: src/api/**`。

5. **概念题**：Auto Memory 的 `MEMORY.md` 在会话开始时加载多少行？  
   正确答案：前 200 行。解释：主题文件按需加载。

6. **实操题**：个人项目偏好不想提交到 git，应放哪里？  
   正确答案：`CLAUDE.local.md`。解释：适合本地私有偏好，应加入忽略。

7. **概念题**：`/init` 命令做什么？  
   正确答案：根据项目结构生成 `CLAUDE.md` 模板。

8. **实操题**：如何完全禁用 Auto Memory？  
   正确答案：设置 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。

9. **概念题**：低优先级 memory 能覆盖高优先级规则吗？  
   正确答案：不能。解释：高优先级层始终优先。

10. **实操题**：跨两个仓库工作，希望同时加载另一个目录的 `CLAUDE.md`，用什么参数？  
    正确答案：`--add-dir /path/to/other`。

## Lesson 03：Skills

1. **概念题**：skill 系统的三层渐进披露是什么？  
   正确答案：metadata、instructions、resources。

2. **实操题**：skill 自动触发最重要的因素是什么？  
   正确答案：frontmatter 中的 `description`。解释：Claude 主要根据描述判断何时调用。

3. **概念题**：`SKILL.md` 建议最大长度是多少？  
   正确答案：500 行以内。解释：大型材料放到 `references/`。

4. **实操题**：如何让 skill 在隔离 subagent 中运行？  
   正确答案：设置 `context: fork` 并指定 `agent` 字段。

5. **概念题**：skill metadata 大约占多少上下文预算？  
   正确答案：约 1%。

6. **实操题**：大型 API 规范应放在哪里？  
   正确答案：skill 目录下的 `references/api-spec.md`。

7. **概念题**：Reference Content 与 Task Content 的区别是什么？  
   正确答案：Reference 提供知识，Task 提供步骤。

8. **实操题**：skill 的 `name` 字段允许哪些字符？  
   正确答案：小写字母、数字和连字符，最长 64 字符。

9. **概念题**：Claude 查找 skills 的优先级是什么？  
   正确答案：Enterprise > Personal > Project；plugin skill 使用命名空间。

10. **实操题**：允许用户手动调用但禁止 Claude 自动调用，应设置什么？  
    正确答案：`disable-model-invocation: true`。

## Lesson 04：Subagents

1. **概念题**：subagent 相比主对话的主要优势是什么？  
   正确答案：在独立干净的上下文窗口中运行，避免污染主对话。

2. **实操题**：agent 定义优先级是什么？  
   正确答案：CLI > Project > User。

3. **概念题**：哪个内置 subagent 使用 Haiku，适合只读探索代码库？  
   正确答案：Explore。

4. **实操题**：如何限制 coordinator agent 能启动哪些 subagents？  
   正确答案：在 `tools` 中使用 `Task(agent_name)` allowlist。

5. **概念题**：`isolation: worktree` 的作用是什么？  
   正确答案：给 agent 独立 git worktree，避免影响主工作区。

6. **实操题**：如何让 subagent 在后台运行？  
   正确答案：在 agent 配置中设置 `background: true`。

7. **概念题**：scope 为 `project` 的 `memory` 字段做什么？  
   正确答案：为该项目创建持久 agent memory 目录。

8. **实操题**：description 中哪些短语能鼓励自动委派？  
   正确答案：`use PROACTIVELY` 或 `MUST BE USED`。

9. **概念题**：subagent 的有效 `permissionMode` 有哪些？  
   正确答案：`default`、`acceptEdits`、`bypassPermissions`、`plan`、`dontAsk`、`auto`。

10. **实操题**：如何恢复之前返回 `agentId` 的 subagent？  
    正确答案：调用 Task tool 时传入 `resume` 参数和对应 `agentId`。

## Lesson 05：MCP

1. **概念题**：MCP 的三种传输协议是什么，推荐哪种？  
   正确答案：HTTP、Stdio、SSE；远程服务器推荐 HTTP，SSE 已弃用但仍支持。

2. **实操题**：如何用 CLI 添加 GitHub MCP server？  
   正确答案：`claude mcp add --transport http github https://api.github.com/mcp`。

3. **概念题**：MCP tool 描述超过上下文窗口 10% 时会怎样？  
   正确答案：自动启用 Tool Search，动态选择相关工具。

4. **实操题**：MCP 配置中环境变量 fallback 语法是什么？  
   正确答案：`${VAR:-default}`。

5. **概念题**：MCP 与 Memory 在数据访问上的区别是什么？  
   正确答案：MCP 访问实时变化的外部数据，Memory 保存稳定偏好和项目上下文。

6. **实操题**：团队成员第一次遇到项目级 `.mcp.json` 会发生什么？  
   正确答案：出现信任该项目 MCP server 的审批提示。

7. **概念题**：`claude mcp serve` 做什么？  
   正确答案：让 Claude Code 自身作为 MCP server 供其他应用调用。

8. **实操题**：MCP tool 默认最大输出是多少？  
   正确答案：25,000 tokens。

9. **概念题**：受管配置中 allow 和 deny 同时匹配时谁优先？  
   正确答案：deny 优先。

10. **实操题**：如何在对话中引用 MCP resource？  
    正确答案：使用 `@server-name:protocol://resource/path` mention 语法。

## Lesson 06：Hooks

1. **概念题**：Claude Code 的四类 hook 是什么？  
   正确答案：Command、HTTP、Prompt、Agent hooks。

2. **实操题**：hook 脚本退出码为 2 会怎样？  
   正确答案：阻塞错误，stderr 会显示给 Claude，工具调用被阻止。

3. **概念题**：PreToolUse hook 从 stdin 收到哪些 JSON 字段？  
   正确答案：`session_id`、`tool_name`、`tool_input`、`hook_event_name`、`cwd` 等。

4. **实操题**：PreToolUse hook 如何修改工具输入？  
   正确答案：stdout 输出包含 `updatedInput` 的 JSON，并以 0 退出。

5. **概念题**：哪个 hook event 支持用 `CLAUDE_ENV_FILE` 持久化环境变量？  
   正确答案：`SessionStart`。

6. **实操题**：只想在 skill 首次加载时运行 hook，应加什么？  
   正确答案：component hook 定义中加 `once: true`。

7. **概念题**：subagent frontmatter 中的 Stop hook 会自动转换成什么？  
   正确答案：`SubagentStop`。

8. **实操题**：如何匹配某个 MCP server 的所有工具？  
   正确答案：使用正则 matcher，例如 `mcp__github__.*`。

9. **概念题**：Claude Code 总共支持多少个 hook event？  
   正确答案：25 个。

10. **实操题**：hook 不触发时最好怎么调试？  
    正确答案：使用 `--debug` 和 `Ctrl+O` verbose 模式。

## Lesson 07：Plugins

1. **概念题**：plugin 的核心 manifest 文件是什么，放在哪里？  
   正确答案：`.claude-plugin/plugin.json`。

2. **实操题**：发布前如何本地测试 plugin？  
   正确答案：`claude --plugin-dir ./my-plugin`。

3. **概念题**：plugin hook 和 MCP 配置中用于引用安装目录的变量是什么？  
   正确答案：`${CLAUDE_PLUGIN_ROOT}`。

4. **实操题**：`pr-review` plugin 中的 `check-security` 命令如何调用？  
   正确答案：`/pr-review:check-security`。

5. **概念题**：plugin 可以打包哪些组件？  
   正确答案：commands、agents、skills、hooks、MCP servers、LSP config、settings、templates、scripts 等。

6. **实操题**：如何从 GitHub 安装 plugin？  
   正确答案：`/plugin install github:username/repo`。

7. **概念题**：plugin `settings.json` 的 `agent` key 做什么？  
   正确答案：指定 plugin 激活时主线程使用的 agent 定义。

8. **实操题**：如何管理 plugin 生命周期？  
   正确答案：使用 `/plugin enable`、`/plugin disable`、`/plugin update plugin-name` 等命令。

9. **概念题**：plugin 相比单独 skills/hooks/MCP 的主要优势是什么？  
   正确答案：单命令安装、可版本化、可分发，并把多个组件打包在一起。

10. **实操题**：plugin hook 配置放在 plugin 目录哪里？  
    正确答案：`hooks/hooks.json`。

## Lesson 08：Checkpoints

1. **概念题**：checkpoint 捕获哪四类内容？  
   正确答案：消息、文件修改、工具使用历史、会话上下文。

2. **实操题**：如何打开 checkpoint 浏览器？  
   正确答案：按 `Esc + Esc` 或使用 `/rewind`。

3. **概念题**：rewind 有哪 5 个选项？  
   正确答案：恢复代码和对话、只恢复对话、只恢复代码、从此处总结、取消。

4. **实操题**：通过 Bash 执行 `rm -rf temp/` 后，checkpoint 能恢复这些文件吗？  
   正确答案：不能。解释：checkpoint 不追踪 Bash 文件系统操作。

5. **概念题**：checkpoint 保留多久？  
   正确答案：最多 30 天。

6. **实操题**：rewind 的 “Summarize from here” 做什么？  
   正确答案：把该点之后的对话压缩成 AI 摘要，同时保留原 transcript。

7. **概念题**：checkpoint 什么时候自动创建？  
   正确答案：每次用户 prompt 时。

8. **实操题**：如何禁用自动 checkpoint？  
   正确答案：设置 `autoCheckpoint: false`。

9. **概念题**：checkpoint 能替代 git commit 吗？  
   正确答案：不能。checkpoint 是会话级且会过期，git 是永久且可共享的。

10. **实操题**：想比较两种方案，推荐 checkpoint 流程是什么？  
    正确答案：干净状态建 checkpoint，尝试方案 A，回退，再尝试方案 B，然后比较。

## Lesson 09：Advanced Features

1. **概念题**：Claude Code 的六种 permission mode 是什么？  
   正确答案：`default`、`acceptEdits`、`plan`、`auto`、`dontAsk`、`bypassPermissions`。

2. **实操题**：如何启用 planning mode？  
   正确答案：`/plan`、`Shift+Tab`/`Alt+M`、`--permission-mode plan` 或默认配置。

3. **概念题**：`opusplan` 模型别名做什么？  
   正确答案：规划阶段用 Opus，执行阶段用 Sonnet。

4. **实操题**：会话中如何切换 extended thinking？  
   正确答案：macOS 用 `Option+T`，其他平台通常用 `Alt+T`。

5. **概念题**：`think` 或 `ultrathink` 是特殊触发词吗？  
   正确答案：不是，它们只是普通 prompt 文本。

6. **实操题**：CI/CD 中如何用 JSON 输出和轮数限制运行 Claude？  
   正确答案：`claude -p --output-format json --max-turns 3 "review code"`。

7. **概念题**：Task List（Ctrl+T）提供什么？  
   正确答案：持久待办列表，可跨 context compaction 保留，也可用 `CLAUDE_CODE_TASK_LIST_ID` 共享。

8. **实操题**：planning mode 中如何用外部编辑器编辑计划？  
   正确答案：按 `Ctrl+G`。

9. **概念题**：`dontAsk` 和 `bypassPermissions` 的区别是什么？  
   正确答案：`dontAsk` 默认拒绝未预批准请求；`bypassPermissions` 跳过所有检查。

10. **实操题**：如何把 CLI 会话交给桌面应用？  
    正确答案：使用 `/desktop`。

## Lesson 10：CLI Reference

1. **概念题**：Claude CLI 的两种主要模式是什么？  
   正确答案：交互式 REPL（`claude`）和 print mode（`claude -p`）。

2. **实操题**：如何把文件 pipe 给 Claude 并得到 JSON 输出？  
   正确答案：`cat error.log | claude -p --output-format json "explain this"`。

3. **概念题**：`-c` 与 `-r` 的区别是什么？  
   正确答案：`-c` 继续最近会话；`-r` 按名称或 ID 恢复指定会话。

4. **实操题**：如何保证 Claude 输出符合 JSON Schema？  
   正确答案：`--output-format json --json-schema '{"type":"object",...}'`。

5. **概念题**：哪个 flag 只在 print mode 有效？  
   正确答案：`--system-prompt-file`。

6. **实操题**：安全审计时如何限制 Claude 只用只读工具？  
   正确答案：`claude --permission-mode plan --tools "Read,Grep,Glob" "audit code"`。

7. **概念题**：agent 定义优先级是什么？  
   正确答案：CLI > Project > User。

8. **实操题**：如何 fork 已有会话尝试不同方案？  
   正确答案：`--resume session-name --fork-session "branch name"`。

9. **概念题**：用户已登录时 `claude auth status` 返回什么退出码？  
   正确答案：0。

10. **实操题**：如何批量处理多个文件？  
    正确答案：用 shell 循环逐个调用 `claude -p`。


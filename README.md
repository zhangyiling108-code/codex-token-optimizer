# Codex Token Optimizer

一个用于降低 Codex 开发过程中 token 浪费的轻量级 Skill。

它不是让 Codex “少做事”，而是让 Codex **少读无关上下文、少跑无效命令、少输出冗余解释，把 token 花在真正有价值的推理和验证上**。

English version: [README.en.md](README.en.md)

## 适合什么场景

这个 Skill 适合在以下场景使用：

- 你发现 Codex token / usage 消耗太快
- 一个开发任务开始变得很长，上下文里混入了旧日志、旧方案、旧错误
- Codex 经常读很多无关文件，或者搜索半天找不到重点
- 终端输出很吵，比如完整 `git diff`、`git log`、`npm install`、测试日志反复进入上下文
- 你在使用很多 MCP、connector、plugin，担心工具定义本身占用大量上下文
- 你想把任务拆小，让 Codex 先规划、再执行、再验证
- 你想在任务结束时生成 handoff，总结给下一个会话继续使用
- 你想把高频工作流写进 `AGENTS.md` 或 Skill，避免每次重复解释

## 怎么触发

安装后，在 Codex 中可以通过类似这些说法触发：

```text
使用 codex-token-optimizer，帮我降低这次开发任务的 token 消耗
```

```text
这个任务可能会很长，先用省 token 的方式规划一下
```

```text
帮我控制上下文，不要读无关文件，不要输出长日志
```

```text
这个会话太长了，帮我生成 handoff，然后用最小上下文继续
```

也可以在开发前主动要求：

```text
在动手前先做 token-efficient preflight：确认目标、最少文件、最少命令和验证路径。
```

## 它能达到什么效果

这个 Skill 会指导 Codex 遵循一套“从源头减少浪费”的工作流：

1. **缩小任务范围**：先明确目标、边界、验收标准，不让 Codex 一上来就大范围探索。
2. **控制上下文**：新任务用新会话，长任务做 compact / handoff，避免旧假设污染新工作。
3. **减少工具噪声**：只启用当前任务需要的 MCP / connector / tool。
4. **精准读文件**：优先用 `rg`、路径、行号、窄范围读取，而不是全仓库乱翻。
5. **压缩终端输出**：优先看 `git diff --stat`、失败行、尾部日志、过滤后的错误，而不是完整日志。
6. **降低回复冗余**：默认输出工程事实、文件、命令、验证结果，不解释显而易见的代码。
7. **保留可靠性**：不会为了省 token 跳过必要测试、验证或高风险分析。

一句话：**它帮你把 Codex 从“边想边乱逛”调整成“先定边界、再精准执行”。**

## Demo

### 场景

你要让 Codex 修一个登录页 bug，但不想让它读完整仓库，也不想让测试日志塞满上下文。

### 用户提示

```text
使用 codex-token-optimizer。

目标：修复登录页点击提交后 loading 不消失的问题。

要求：
- 先不要改代码
- 先找出最可能相关的文件
- 只读取必要文件
- 命令输出不要超过 80 行
- 给我一个最小修改计划和验证命令
```

### Skill 期望 Codex 的工作方式

```text
1. 先用 rg 搜索 login / submit / loading / isLoading
2. 汇总 2-5 个最可能相关文件
3. 只读取命中文件的相关片段
4. 输出最小修改计划
5. 获得足够上下文后再编辑
6. 运行针对性测试
7. 测试失败时只返回失败摘要和关键错误行
```

### 更省 token 的命令示例

```bash
rg -n "login|submit|loading|isLoading" src
git diff --stat
npm test -- --runInBand 2>&1 | tail -n 80
```

### Handoff 示例

当任务结束或会话变长时，可以要求：

```text
用 codex-token-optimizer 生成 handoff，包含目标、相关文件、已改动文件、命令、测试结果、风险和下一步。
```

输出应类似：

```markdown
# Handoff

Goal: Fix login submit loading state not resetting.
Current state: Root cause found in login submit error branch.
Relevant files:
- src/pages/Login.tsx
- src/hooks/useLogin.ts
Files changed:
- src/hooks/useLogin.ts
Commands run:
- rg -n "loading|isLoading|submit" src
- npm test -- Login
Tests passed:
- Login.test.tsx
Known risks:
- OAuth login path not covered by this test.
Exact next task:
- Add one regression test for OAuth error path.
```

## 安装

把这个仓库放到 Codex skills 目录中：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/zhangyiling108-code/codex-token-optimizer.git ~/.codex/skills/codex-token-optimizer
```

重启或刷新 Codex 后即可使用。

## 文件结构

```text
codex-token-optimizer/
├── SKILL.md
├── README.md
├── README.en.md
└── agents/
    └── openai.yaml
```

## 注意

省 token 不等于少验证。

这个 Skill 的目标是减少无关上下文和无效输出，而不是让 Codex 在不了解代码的情况下猜答案。遇到架构、迁移、安全、复杂 bug 时，应该主动提高推理力度和验证强度。

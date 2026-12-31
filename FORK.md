# laokashouji-agy-cli

这是 Magpie 社区插件 agy-cli（`@magpie-community/opencode-agy-cli-auth`）的修改版，代码来自 [magpie-community/plugins](https://github.com/magpie-community/plugins) 的 `packages/agy-cli` 目录，额外包含以下修复：

- Claude Code 使用原 agy 会话生成的摘要继续对话时，首次沿用该会话。若再次压缩时 agy 自身窗口尚未明显缩小，则新开会话。其他客户端自行折叠历史时，沿用上游的保护：窗口过满、连续压缩，或实测窗口已达 65,536 tokens 且折叠后的历史连同系统指令估算不足该窗口一半时，新开会话。
- 上游自 `0.1.200` 起用 SQLite 记录的实测窗口估算后续工具步。Fork 也使用单次模型调用返回的精确用量校准窗口，并在 Claude Code 压缩后按新历史重新计算后续增量。
- 对话中途切换工作目录（如 Claude Code 执行裸 `cd` 导致 `x-magpie-work-dir` 变化）时，继续沿用原来的 agy 会话，不再销毁会话并截断历史。
- SQLite 步级用量（`gen_metadata`）在同次生成拆出带文本/思考的后续工具响应、agy 内部压缩使 ACP 累计大于库内记录，或已验证可用库出现单轮瞬态回退时，不再永久关闭进程级读取；已回退估算时若 `end_turn` 窗口显著缩水则同步下调 `contextAnchor`。
- 上游自 `0.1.152` 起将 `sessions.json` 持久化上限提高到 256。自 `0.1.295` 起，上游也支持通过 `AGY_BRIDGE_MAX_PARKED` 设置上限（正整数，无效值回退到 256）。Fork 按需读取该配置，并优先保留有状态对话，一次性/无状态请求（如后台摘要、记忆蒸馏）不挤占长会话的 `sessions.json` 与进程池 `evictLRU` 名额，且采用更短的空闲回收时间（`AGY_BRIDGE_EPHEMERAL_IDLE_MS`，默认 60s）。上游自 `0.1.210` 起允许新对话复用空闲进程。Fork 让一次性请求只复用临时会话的空闲进程，并在空闲进程数超过 `AGY_BRIDGE_MAX_IDLE` 时优先保留有状态会话。刚生成压缩摘要或取消回复的会话仍需原进程续聊，按原空闲超时回收。
- Claude Code `/btw` 旁路提问自动隔离到独立临时会话（不写入 `sessions.json`、完成后立即回收），不再污染主会话 `expectedMessages` 或在主会话忙时触发 503。
- 客户端在交付 `tool_result` 后、模型生成中途取消请求（HTTP 499）并丢弃半截回复继续发后续指令时，沿用已取消的原活会话，不再因残留 `tool_result` 触发 `forceNew` 强杀会话。

上游自 `0.1.145` 起已原生支持 `ToolSearch` 动态新增工具时在同一会话提交结果、重新加载工具并继续。fork 保留了工具重新加载失败时回退的回归测试。

上游自 `0.1.277` 起将 Gemini 4 Neon 的默认上下文窗口恢复为 1,048,576 tokens，`0.1.278` 起 Gemini Helium 沿用相同规则。显式将 `AGY_CLI_AUTO_COMPACT_OVERRIDE` 设为空字符串或纯空白时，窗口回到 524,288 tokens。历史回放预算随窗口调整。Fork 保留 Neon 四档 effort 和 `[1m]` 别名的回归测试。

## 安装

```sh
magpie plugin add github:Laokashouji/laokashouji-agy-cli
```

包名和官方版相同，安装后会替换官方版。之后执行 `magpie plugin update` 即可获取新版本。

## 与上游同步

本仓库已接入通用框架 [forksync](https://github.com/Laokashouji/forksync)（配置位于仓库根目录 `.forksync.yaml`）：日常由轻量巡检拉取上游新提交并在隔离 worktree 中合并、跑全量 `bun test`，无冲突时直接推送 `main` 与 `upstream`；仅在遇到合并冲突或测试失败时交由 AI 解冲突并经 `forksync publish` 门禁复验后推送。

仓库内的 `.github/workflows/sync-upstream.yml` 保留为手动触发（`workflow_dispatch`）的备用入口。`upstream` 分支是上游 `packages/agy-cli` 目录的原样历史。

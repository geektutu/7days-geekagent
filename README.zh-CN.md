[English](./README.md) | 简体中文

# GeekAgent 路线图（Day 1 – Day 28）

> 项目定位：纯实验性质，用**最简单**的方式实现一个 Agent，对标 PI / OpenCode。
> 四条原则：① 每天实现一个功能，都是最简单的实现；② 每天的功能在前一天基础上**新增**，不侵入式修改（两处例外见 Day 2 / Day 4 说明）；③ 每天交付可运行的成果；④ 每天代码量控制在 100–300 行（500 行封顶），宁缺毋滥。

## 运行

```bash
npm run dev -- dayN/index.ts
```

## 每日计划

### 阶段 A：地基（Day 1–4）——能聊，且开始动手

| Day | 功能 | 最简单实现说明 |
|---|---|---|
| 1 | [REPL + 流式多轮对话](https://geektutu.com/post/geekagent-day1.html) | `readline` 逐行读，`Chat` 类持有 history，OpenAI 兼容接口流式输出 |
| 2 | [工具调用循环](https://geektutu.com/post/geekagent-day2.html) | 模型返回 `tool_call` → 执行 → 结果回传 → 继续；第一个工具：当前时间。（例外：允许对 `Chat` 类做结构性调整以支撑 tool_calls delta） |
| 3 | [Shell 执行工具](https://geektutu.com/post/geekagent-day3.html) | `child_process` 执行命令，超时 + 输出截断 + 执行前确认（确认逻辑独立成函数，供后续权限模型替换） |
| 4 | [文件读写工具 + 工具收口](https://geektutu.com/post/geekagent-day4.html) | `ls`/`read`/`glob` 只读免确认；`write`/`patch` 写入前展示 diff + 确认；顺手为攒下的 7 个工具立统一 `Tool` 接口 + 注册表 —— Agent 首次闭环「读 → 改 → 验证」 |

### 阶段 B：上下文与展示（Day 5–7）——聊得长、分得开、用量看得见

| Day | 功能 | 最简单实现说明 |
|---|---|---|
| 5 | [历史压缩](https://geektutu.com/post/geekagent-day5.html) | history 超长时用模型摘要旧文，腾出上下文 |
| 6 | [多会话 + 会话持久化](https://geektutu.com/post/geekagent-day6.html) | `/new` `/sessions` `/open` 内存多会话；`/save` `/load` 全部会话与当前 ID 落 `.geekagent/sessions.json`，退出自动保存 |
| 7 | [轻量 TUI + 用量显示](https://geektutu.com/post/geekagent-day7.html) | 右侧常驻面板实时显示本轮/累计 tokens 与上下文占用比例；流式回复与工具进度行全部进主区并着色。Alt 屏 + 双栏整帧重绘 |

### 阶段 C：安全与权限（Day 8）——敢动手也兜得住

| Day | 功能 | 最简单实现说明 |
|---|---|---|
| 8 | [权限模型 + 目录隔离 + 敏感信息保护 + 撤销](https://geektutu.com/post/geekagent-day8.html) | 工具级策略（ask/allow/deny）与允许访问的根目录由 `.geekagent/GeekAgent.json` 配置；文件工具只允许在根目录内读写，工具结果自动屏蔽 KEY 类环境变量；写文件前备份最近状态，`/undo` 恢复 |

### 阶段 D：能力进阶（Day 9–12）——更像一个真正的 Agent

| Day | 功能 | 最简单实现说明 |
|---|---|---|
| 9 | [任务规划器 + 子 Agent 拆分](https://geektutu.com/post/geekagent-day9.html) | 维护 TODO 列表逐步执行，`/todos` 查看；大任务拆成子任务串行执行（简单 pipeline，非并行） |
| 10 | [项目指令 + 可检索长期记忆](https://geektutu.com/post/geekagent-day10.html) | 项目根 `AGENTS.md` 全量注入 system prompt；运行时重要结论写入 memory 文件，跨会话按关键词搜索复用 |
| 11 | [技能系统](https://geektutu.com/post/geekagent-day11.html) | `skills/` 目录 = 一组 system prompt + 工具集合，`/use <name>` 按需加载 |
| 12 | [代码搜索 + Web 抓取](https://geektutu.com/post/geekagent-day12.html) | `search` 工具（ripgrep 风格）仓库内检索；`fetch` 网页转 markdown，让模型看见外面的世界 |

### 阶段 E：记忆与知识库（Day 13–14）——记得住、读得懂

| Day | 功能 | 最简单实现说明 |
|---|---|---|
| 13 | [记忆升级（BM25 分块检索 + 自动唤起）](https://geektutu.com/post/geekagent-day13.html) | `memory_search` 从「整条关键词包含」升级为「按窗口切块 + BM25 打分」，长条目也能精确命中段落；每轮把用户原话切 bigram 自动检索，相关记忆直接拼进 system prompt，模型不用自觉去查 |
| 14 | [轻 RAG 知识库](https://geektutu.com/post/geekagent-day14.html) | `rag_add` 批量采集（内部 fetch 全文落盘、不经模型上下文）→ 切块 → 复用 Day 13 的 BM25 打分 → `rag_search` 按问检索带来源；`/rag` 命令离线建库 |

### 阶段 F：生态互联（Day 15–16）——工具不必自己写

| Day | 功能 | 最简单实现说明 |
|---|---|---|
| 15 | [MCP 工具接入](https://geektutu.com/post/geekagent-day15.html) | `.geekagent/mcp.json` 声明 server；启动时 spawn 子进程，在 stdio 上按行收发 JSON-RPC：initialize 握手 → tools/list 拉工具 → 以 `mcp_<服务>_<工具>` 注册进 Day 4 注册表；调用转发 tools/call，默认 ask 确认 |
| 16 | [插件框架 + Web 对话界面](https://geektutu.com/post/geekagent-day16.html) | 启动时扫描 `plugins/*/plugin.ts`，通过 `PluginContext` 注册命令、工具和生命周期钩子；echo 插件演示扩展能力，web 插件启动 HTTP 服务并用 SSE 复用现有对话与工具循环 |


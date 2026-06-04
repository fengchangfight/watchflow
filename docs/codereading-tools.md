# 源码阅读方法论：20 分钟掌握陌生项目

> 以本次 Watchflow 分析为例，还原思维过程、工具选择和具体命令。

## 核心原则

**先广度后深度，先结构后细节。** 不要逐行读代码，像侦探一样——先画出全貌，再聚焦关键线索。

## 六步分析法

### 第一步：项目名片（2 分钟）

**目标**：一句话说清项目是干什么的、用什么技术栈。

**必读文件**：`pyproject.toml` → `README.md`

**从 pyproject.toml 能读到**：
```
项目名称 → watchflow
描述 → "Agentic GitHub Guardrails"
入口点 → "src.main:app"
依赖 → langgraph, langchain-openai, fastapi, structlog...
```
> 📌 依赖列表就是技术栈速览。看到 `langgraph`+`fastapi` 就能推断：异步 Web 服务 + AI Agent。

**从 README 能读到**：
- 定位：GitHub 治理引擎，规则在 YAML 中，挂在 PR/push 上
- 输出：Check Run + PR Comment

> 📌 README 第一段通常包含完整的 elevator pitch。

### 第二步：依赖图谱（1 分钟）

**目标**：搞清目标框架在项目中出现在哪、怎么用。

**工具**：`search_codebase` 全局正则搜索。

**操作**：
```
"langgraph"    → 23 个匹配，分布在 6 个 agent 目录中
"from langgraph" → 7 个文件精确导入
"StateGraph"   → 所有图构建点
"add_conditional_edges" → 条件分支使用处
```

> 📌 先搜框架名（广度），再搜具体 API（精度）。两轮搜索就能定位所有使用点。

### 第三步：罗塞塔石碑（3 分钟）

**目标**：理解架构契约——所有组件必须遵守的共同约定。

**必读三件套**：
1. 抽象基类 `base.py` — 模板方法模式，看懂 `_build_graph()` + `execute()` 就懂了架构
2. 应用入口 `main.py` — FastAPI + Webhook 路由 + 事件分发
3. 工厂 `factory.py` — 6 种 Agent 按名称创建

从 `BaseAgent` 的 30 行 `__init__` 就能推出：每个 Agent = 一个编译好的 StateGraph，通过 `ainvoke` 异步执行，共享重试/超时基础设施。

> 📌 抽象基类 + 工厂 + 入口三件套读完，就能画出组件创建→组装→调用全链路。

### 第四步：标本深读（5 分钟）

**目标**：选 1-2 个最能代表架构特征的实现深入读。

**选择标准**：
- 挑**最复杂**的 → 理解能力上限：`RuleEngineAgent`（5 节点，混合策略）
- 挑**最特殊**的 → 理解灵活性：`RuleFeasibilityAgent`（含条件分支）

**怎么读**：
1. 先看 `_build_graph()` — 图结构一目了然（相当于建筑蓝图）
2. 再看 `nodes.py` — 每个节点的具体行为
3. 最后看 `execute()` — 如何组装初始状态并驱动图

> 📌 `_build_graph()` 是 LangGraph 项目的"算法导览图"。不需要翻开每块砖。

### 第五步：追踪调用链（3 分钟）

**目标**：理解数据如何在系统中流动。

**核心方法：逆依赖搜索**

```
搜索 "RuleEngineAgent"   → factory.py, event_processors/*
搜索 "execute\(.*event_type" → processor.py 中的调用点
顺藤摸瓜 → main.py → webhook handlers → processors → agents
```

完整调用链：
```
GitHub Webhook → Dispatcher → Handler → TaskQueue → Processor → Agent.graph.ainvoke()
```

> 📌 逆着依赖方向搜——用类名/方法名搜调用方，比顺着入口读效率高 10 倍。

### 第六步：悟"为什么"（2 分钟）

**目标**：理解设计决策和权衡。

**信息来源优先级**：
1. docstring → 开发者自述意图
2. CHANGELOG.md → 版本变迁原因
3. 代码注释 → `# NOTE:`、`# HACK:` 标记处
4. 配置常量 → `batch_size=3`、`timeout=60` 背后都有考量

**本次分析发现的关键决策**：

| 决策 | 原因 |
|------|------|
| 混合策略（Validator 优先，LLM Fallback） | 80% 规则用确定性条件，省 LLM 成本 |
| 每个 Agent 编译自己的 StateGraph | 隔离性 |
| 单节点 Agent 也用 LangGraph | 架构一致性 |
| `batch_size=3` 并发调 LLM | 避免 API rate limit |
| Pydantic 模型作 State | 类型安全 + 自动序列化 |

> 📌 读完自问：①为什么选这框架？②为什么分这些模块？③哪里体现了 trade-off？

## 工具箱速查

| 场景 | 工具 | 用途 |
|------|------|------|
| 项目身份 | `read_files` pyproject.toml+README | 名、描述、依赖、入口 |
| 框架定位 | `search_codebase` "框架名" | 全局搜索引用 |
| 架构契约 | `read_files` base.py+factory.py | 抽象基类+工厂 |
| 调用链路 | `search_codebase` 类名/方法名 | 逆依赖搜索 |
| 图结构 | `read_files` `_build_graph()` | LangGraph 核心 |
| 节点行为 | `read_files` nodes.py | 各节点实现 |
| 历史决策 | `read_files` CHANGELOG.md | 版本变迁原因 |

## 思维模型

```
① 项目名片（pyproject.toml + README）
        ↓ What
② 依赖图谱（search_codebase 全局搜索）
        ↓ Where
③ 罗塞塔石碑（base.py + main.py + factory.py）
        ↓ How（骨架）
④ 标本深读（最复杂 + 最特殊的 Agent）
        ↓ How（细节）
⑤ 追踪调用链（逆依赖搜索）
        ↓ Flow
⑥ 悟为什么（docstring + CHANGELOG + 注释）
        ↓ Why

总耗时：~15-20 分钟
```

**最重要心法**：你不是在"读"代码，你在"审问"代码。每轮阅读都要回答一个具体问题。没有问题 = 浪费时间。


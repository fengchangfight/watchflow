# Watchflow — LangGraph 源码阅读笔记

## 项目概述

**Watchflow** 是一个 **GitHub 治理引擎**（Agentic GitHub Guardrails），以 GitHub App 形式部署，通过 Webhook 监听 PR、push、deployment 等事件，读取仓库中的 `.watchflow/rules.yaml` 规则文件，用**条件引擎（conditions）+ LLM 推理**的混合策略对事件进行合规评估，并以 Check Run 和 PR Comment 的形式反馈违规结果。

核心定位：**"Repo-native governance layer"** — 不引入新 Dashboard，规则以 YAML 形式存放在仓库中，工程师无需切换上下文。

---

## LangGraph 在项目中的使用方式

### 架构模式：`BaseAgent` + `StateGraph`

所有 Agent 继承自 `BaseAgent`（`src/agents/base.py`），抽象方法 `_build_graph()` 强制子类构建并返回一个编译好的 LangGraph `StateGraph`：

```python
# src/agents/base.py
class BaseAgent(ABC):
    def __init__(self, ...):
        self.llm = get_chat_model(agent=agent_name)
        self.graph = self._build_graph()  # 每个 Agent 在构造时即完成图的编译

    @abstractmethod
    def _build_graph(self) -> Any:
        """Build the LangGraph workflow."""
        pass
```

所有 Agent 的执行入口统一为：`await self.graph.ainvoke(initial_state)`，即每个 Agent 本质上是一个**编译好的 StateGraph**，通过异步 ainvoke 驱动。


---

## 各 Agent 的 LangGraph 工作流详解

### 1. `RuleEngineAgent` — 核心规则引擎（最复杂）

**文件路径**：`src/agents/engine_agent/agent.py` + `nodes.py`

**为什么用 LangGraph**：规则评估需经过多个阶段（分析→策略选择→执行→校验），每个阶段有明确输入输出，天然适合 DAG 建模。

**图结构（线性 5 节点）**：

```
START → analyze_rule_descriptions → select_validation_strategy
        → execute_validator_evaluation → execute_llm_fallback
        → validate_violations → END
```

**节点职责**：

| 节点 | 职责 |
|------|------|
| `analyze_rule_descriptions` | 过滤当前 event_type 匹配的规则 |
| `select_validation_strategy` | LLM 为规则选策略：`VALIDATOR`（快速条件）/ `LLM_REASONING` / `HYBRID`。已有条件对象的规则直接走 FAST PATH |
| `execute_validator_evaluation` | 对 VALIDATOR 策略的规则并发执行条件检查（`asyncio.gather`） |
| `execute_llm_fallback` | 对 LLM_REASONING / HYBRID 规则分批（batch_size=3）调 LLM |
| `validate_violations` | 汇总返回最终 violations |

**关键设计决策 — 混合策略（Hybrid）**：
80% 的常见规则（`require_linked_issue`、`max_lines`、`title_pattern` 等）通过**确定性条件类**完成，零 LLM 调用；只有复杂/自定义规则才 Fallback 到 LLM。实现"快 + 灵活"的平衡。


### 2. `RuleFeasibilityAgent` — 规则可行性检查

**文件路径**：`src/agents/feasibility_agent/agent.py`

**为什么用 LangGraph**：需要条件分支 — 可行则生成 YAML，不可行则直接结束。

**图结构**：

```
START → analyze_feasibility ──┬── is_feasible=True → generate_yaml → END
                               └── is_feasible=False → END
```

使用 `add_conditional_edges` 实现运行时分支，这是 LangGraph 相对简单函数链的核心优势。

### 3. `RepositoryAnalysisAgent` — 仓库分析

**文件路径**：`src/agents/repository_analysis_agent/agent.py`

**图结构（线性 5 节点）**：

```
START → fetch_metadata → fetch_pr_signals → generate_report
        → generate_rules → generate_reasonings → END
```

"收集数据 → 诊断问题 → 开处方 → 解释处方" 的 pipeline，通过 `AnalysisState` 在节点间传递累积上下文。

### 4. `ReviewerRecommendationAgent` — 审阅者推荐

**文件路径**：`src/agents/reviewer_recommendation_agent/agent.py`

**图结构（线性 3 节点）**：

```
START → fetch_pr_data → assess_risk → recommend_reviewers → END
```

前两步确定性逻辑，最后一步 LLM 排序并生成自然语言推荐理由。

### 5. `RuleExtractorAgent` & `AcknowledgmentAgent` — 单节点图

**文件路径**：`src/agents/extractor_agent/agent.py`、`src/agents/acknowledgment_agent/agent.py`

两者都是单节点：`START → extract/evaluate → END`。虽然只有单节点，仍用 LangGraph 封装，原因：
1. **统一接口**：所有 Agent 都通过 `_build_graph()` + `graph.ainvoke()` 执行
2. **可扩展性**：未来可加入后处理步骤而不需重构入口

---

## 为什么 Watchflow 选择 LangGraph

### 1. 多步骤工作流的声明式建模

核心 Rule Engine 有 5 个处理阶段，阶段之间有明确的数据依赖。LangGraph 的 `StateGraph` + `add_node` + `add_edge` 提供了清晰的声明式 DAG 定义方式，比手写 if-else 链更易理解和维护。

### 2. 条件分支（Conditional Edges）

`RuleFeasibilityAgent` 需要根据可行性结果决定是否生成 YAML，`add_conditional_edges` 让分支逻辑成为图的一部分，而非隐藏在代码中。

### 3. 统一的状态传递机制

所有 Agent 使用 Pydantic 模型作为 State（如 `EngineState`、`FeasibilityState`、`AnalysisState`），LangGraph 自动在每个节点间传递和更新状态（通过 `state.model_dump()` 返回 dict），避免手动管理数据流转。

### 4. 统一的 Agent 架构

通过 `BaseAgent._build_graph()` 抽象，6 个 Agent 都遵循相同的初始化模式（`self.graph = self._build_graph()`）、执行模式（`self.graph.ainvoke(initial_state)`），这使得代码结构高度一致，易于理解和扩展。

### 5. 异步友好

所有 Agent 都需要调用 GitHub API 和 LLM API（I/O 密集操作），LangGraph 的 `ainvoke` + 节点内 `asyncio.gather` 实现了高效的并发。

### 6. 混合策略的执行编排

核心需求是"确定性的条件检查优先，LLM 推理作为 Fallback"，LangGraph 的节点隔离使得两种执行路径可以共存于同一工作流中，通过 strategy selection 节点动态决定后续走哪个路径。

---

## 架构总览

```
GitHub Event → Webhook Router → Handler → TaskQueue → Processor
                                                        ↓
                                                  RuleEngineAgent (LangGraph)
                                                        ↓
                                                  Check Run + PR Comments
```

```
                BaseAgent (ABC)
                     |
   ┌──────┬──────┬──────┼──────┬──────┬──────┐
   |      |      |      |      |      |      |
Engine  Feas.  Extract Ack.  Repo.  Review
Agent   Agent  Agent   Agent  Analysis Recommendation
                                Agent    Agent
(5-node (cond.  (1-node (1-node (5-node (3-node
 linear) branch) linear) linear) linear) linear)
```

所有 Agent 统一通过 `src/agents/factory.py::get_agent(type, **kwargs)` 工厂函数创建。

---

## 关键文件索引

| 文件 | 职责 |
|------|------|
| `src/agents/base.py` | Agent 抽象基类，统一 `_build_graph()` + `execute()` + 重试/超时 |
| `src/agents/factory.py` | Agent 工厂，按名称创建实例 |
| `src/agents/engine_agent/agent.py` | 核心规则引擎，5 节点线性图 |
| `src/agents/engine_agent/nodes.py` | 引擎图节点实现（analyze, select strategy, validate, LLM fallback） |
| `src/agents/feasibility_agent/agent.py` | 可行性检查，条件分支图 |
| `src/agents/repository_analysis_agent/agent.py` | 仓库分析，5 节点线性图 |
| `src/agents/extractor_agent/agent.py` | 规则提取，1 节点图 |
| `src/agents/acknowledgment_agent/agent.py` | 违规确认，1 节点图 |
| `src/agents/reviewer_recommendation_agent/agent.py` | 审阅者推荐，3 节点图 |
| `src/main.py` | FastAPI 应用入口，注册 webhook 路由和事件处理器 |
| `src/webhooks/dispatcher.py` | Webhook 事件分发 |
| `src/event_processors/pull_request/processor.py` | PR 事件处理器（调用 RuleEngineAgent） |
| `src/rules/registry.py` | 条件（condition）注册中心，`AVAILABLE_CONDITIONS` |



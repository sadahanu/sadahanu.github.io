---
title: "Multi-Agent or Single Agent? A Practitioner's Perspective on Choosing the Right Architecture"
date: 2026-02-23
tags: ["agents", "llm", "multi-agent", "architecture", "research"]
author: "Zhou Yu"
description: "A practical framework for when to use single-agent vs multi-agent systems, grounded in recent research and production experience."
showToc: true
TocOpen: false
---

Multi-agent frameworks are everywhere right now. If you follow AI Twitter, you've probably seen dozens of posts about how orchestrating multiple agents can solve any complex task. But here's a finding that should give you pause: in controlled experiments, all multi-agent variants degraded performance by 39–70% on sequential reasoning tasks (Kim et al., 2025). Meanwhile, Anthropic's multi-agent research system outperformed single-agent Claude Opus 4 by 90.2% on breadth-first research queries (Anthropic, 2025).

So which is it? The answer, unsatisfyingly but honestly, is: it depends. But "it depends" doesn't have to be where the conversation ends. This post lays out a practical framework for when to use single-agent systems (SAS) versus multi-agent systems (MAS), grounded in recent research and production experience from teams that have shipped both.

## What counts as a multi-agent system?

Before we can compare, we need to define terms — and the boundary isn't as obvious as it seems. Consider a simple task: generating a to-do list from daily emails.

- **Design 1:** A single LLM summarizes each email and organizes action items.
- **Design 2:** One LLM summarizes emails, then passes those summaries to a second LLM to extract action items.

Is Design 2 a multi-agent system? What if both calls use the same model? What if Design 1's LLM calls a tool API to fetch and summarize emails autonomously?

Following the formalization from Kim et al. (2025), the key differentiator is whether there is a **predefined communication topology and orchestration policy** between agents. An agent system S = (A, E, C, Ω) consists of agents, an environment, a communication topology C, and an orchestration policy Ω. When |A| = 1, it's SAS; when |A| > 1, it's MAS.

Under this definition, Design 2 is a MAS: the summarize-agent feeds into the action-item-agent through a defined topology. Design 1 is a SAS — even if the LLM autonomously breaks the task into two steps, it does so through prompting or in-context learning, not through predefined inter-agent communication.

This distinction matters because it separates **architecture from behavior**. A single agent can execute multi-step workflows autonomously. The question is whether you should hard-wire those steps into separate agents.

## Parallel multi-agent: when ensemble gains meet coordination costs

Parallel MAS is the most intuitive multi-agent pattern: split a task across agents running simultaneously, then combine results. Kim et al. (2025) identifies four topologies:

- **Independent:** Each agent works alone, results go to an aggregator. No peer communication.
- **Centralized:** An orchestrator distributes tasks and validates results.
- **Decentralized:** All agents communicate with each other freely.
- **Hybrid:** Orchestrator plus selective peer-to-peer exchange.

![Architectural comparison of agent methods with objective complexity metrics](/img/table2-agent-topologies.png)
*Table 2 | Architectural comparison of agent methods with objective complexity metrics. Computational complexity measured in terms of LLM calls, coordination overhead, and parallelization potential.*

Their controlled evaluation across 180 configurations produces several findings that are directly actionable.

### 1. Coordination overhead is real and measurable

Under fixed token budgets, tool-heavy tasks suffer disproportionately from multi-agent overhead. MAS fragments state and adds synchronization costs. Anthropic's production data reinforces this: their multi-agent research system uses approximately **15× more tokens** than standard chat interactions (Anthropic, 2025). For economic viability, the value of the task must justify that cost.

### 2. Strong single agents reduce the need for parallel MAS

Coordination yields diminishing or negative returns once the SAS baseline exceeds roughly ~45% accuracy (β = −0.408, p < 0.001). As the base model gets stronger, the benefit of parallel agents shrinks, and coordination overhead can dominate.

This aligns with Xu et al. (2026), who show that a single agent can match the performance of homogeneous multi-agent workflows through multi-turn conversations — with additional efficiency gains from KV cache reuse. Their proposed algorithm **OneFlow** automatically adapts multi-agent workflow patterns for single-agent execution, reducing inference costs without accuracy loss.

### 3. Topology changes failure modes

Error amplification is topology-dependent. Independent systems amplify errors **17.2×** because mistakes propagate unchecked into aggregation, while centralized coordination contains this to **4.4×** through validation gating. The naive "just ensemble it" approach is not safe for agentic tasks — without coordination, errors can cascade into confidently wrong final outputs.

### 4. Task type determines the winning architecture

| Task Type | Best Architecture | Relative Improvement |
|---|---|---|
| Parallelizable financial reasoning | Centralized | +80.8% |
| Dynamic web navigation | Decentralized | +9.2% |
| Sequential reasoning/planning | SAS | MAS degrades 39–70% |

This last finding is critical. LangChain's Harrison Chase summarized the pattern well: multi-agent systems designed for "reading" tasks (research, analysis, information gathering) tend to be more manageable than those for "writing" tasks (code generation, content creation). When multiple agents write simultaneously, their conflicting implicit decisions produce incompatible outputs.

## Serial multi-agent: workflow, observability, and the case for explicit stages

Serial MAS (workflow-style agents) is the other common pattern: "Planner → Executor → Checker" where each stage consumes upstream outputs and produces structured downstream inputs. Unlike parallel MAS, the value proposition here is less about raw performance and more about **engineering discipline**.

### 1. A strong single agent can already do multi-step reasoning

With modern models, a single agent equipped with the right tools can break down complex tasks autonomously. The ReACT paradigm (Reason → Observe → Act) enables iterative problem-solving through a loop. Li (2026) shows that a multi-agent system can be "compiled" into an equivalent single-agent system, trading inter-agent communication for skill selection — with substantially reduced token usage and latency while maintaining competitive accuracy.

However, Li also identifies a critical limit: **skill selection accuracy exhibits a phase transition** — it remains stable up to a critical library size, then drops sharply. Semantic confusability among similar skills drives this degradation more than raw library size.

### 2. The real case for serial MAS: evaluation, observability, and reliability

Cognition's Walden Yan argued that multi-agent architectures lead to "fragile systems due to poor context sharing and conflicting decisions." But his argument is primarily about naive parallel MAS, not serial workflows. Serial MAS — where each agent stage has a well-defined input/output contract — provides distinct engineering benefits:

- **Evaluation boundaries.** Clearly separated agent roles enable clean testing. You can measure the precision of your "intent classifier" agent independently from your "action executor" agent, and A/B test a single stage without revalidating the entire pipeline.
- **Failure isolation and recovery.** When a monolithic agent fails at step 7 of a 10-step task, diagnosing the root cause is painful. With serial MAS, you can design explicit failure modes and recovery strategies per stage.
- **Team scalability.** Serial MAS naturally maps to team ownership — one team owns the retrieval agent, another the reasoning agent, another response generation — each with their own metrics, SLAs, and deployment cadence.
- **Observability.** Serial MAS gives you structured logs with clear attribution: which agent made which decision, what context it received, what it produced.

These benefits apply most strongly when the task has a clear step-by-step workflow with well-defined stage boundaries. Tasks that require free-form exploration and dynamic re-planning often fight against rigid workflow structures.

### 3. A note on context management

Some practitioners argue that MAS provides better context management by keeping each agent's window focused. But SAS can also manage context effectively — writing intermediate results to files, summarizing conversation history, and loading context on demand. Cognition's own approach uses a single-threaded agent with **hierarchical context compression**: a summarizer model condenses history to keep the main agent's context focused without splitting into independent peers.

Context management is an orthogonal concern — it can be solved within either SAS or MAS paradigms.

## A decision framework

Rather than defaulting to multi-agent because it sounds sophisticated, or single-agent because it's simpler, consider these factors:

**Favor SAS when:**
- Your base model is strong (SAS baseline > ~45% on the target task)
- The task is sequential with tight dependencies between steps
- The task is "write-heavy" (code generation, content creation) where coherence matters
- Context sharing across all reasoning steps is critical
- You want to minimize token costs and latency

**Consider parallel MAS when:**
- Using weaker/cheaper models where ensemble gains outweigh coordination costs
- The task is naturally parallelizable with independent subtasks
- The task is "read-heavy" (research, analysis, information gathering)
- Breadth of exploration matters more than depth of reasoning
- You have the token budget to justify 15× the cost of single-agent

**Consider serial MAS when:**
- You need production observability and per-stage evaluation boundaries
- The task has a clear SOP with well-defined stage contracts
- Multiple teams need to own and iterate on different parts of the pipeline
- Failure isolation and recovery are critical requirements
- Stability and maintainability outweigh maximum flexibility

These aren't mutually exclusive. Many production systems combine patterns. Claude Code, for example, operates primarily as a single agent looping over plan → act → verify, but also supports delegating to custom sub-agents for well-scoped tasks — never running them in parallel, and only for answering questions rather than writing code, because the sub-agent lacks the main agent's full context (Yan, 2025). Anthropic's Research system uses parallel sub-agents for the reading/gathering phase, but deliberately handles the writing/synthesis phase in a single unified agent call.

**The best architectures are pragmatic, not dogmatic.**

---

## References

- Kim et al. (2025). *Towards a Science of Scaling Agent Systems*. arXiv:2512.08296
- Xu et al. (2026). *Rethinking the Value of Multi-Agent Workflow: A Strong Single Agent Baseline*. arXiv:2601.12307
- Li (2026). *When Single-Agent with Skills Replace Multi-Agent Systems and When They Fail*. arXiv:2601.04748
- Yan, W. (2025). *Don't Build Multi-Agents*. Cognition Blog
- Anthropic (2025). *How we built our multi-agent research system*. Anthropic Engineering
- Chase, H. (2025). *How and when to build multi-agent systems*. LangChain Blog
- Zechner, M. (2025). *What I learned building an opinionated and minimal coding agent*.

---

*The views expressed here are my own and do not reflect the views of my employer.*

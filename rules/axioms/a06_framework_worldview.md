---
id: axiom_a06_framework_worldview_2026
category: ai_agentic
created: 2026-02-23
updated: 2026-02-23
---

# A06: Framework Choice is Worldview Lock-in

## 1. Core Axiom

Choosing an AI framework in a rapidly evolving field is not a technical decision — it's a philosophical bet on future adaptability. Every framework is not just a collection of tools, but a complete worldview: about how agents should think, collaborate, and execute. Choosing a framework means seeing the world through the framework author's lens, which, at a moment when the field's foundations haven't yet solidified, severely limits the depth of your understanding and ability to adapt.

---

## 2. Deep Derivation

### 2.1 Every Framework is a Worldview

The mainstream frameworks in the agentic AI field each represent a different understanding of what an agent fundamentally is. AutoGen believes multi-agent asynchronous collaboration is the key to solving complex problems — its entire architecture revolves around message passing and inter-agent dialogue. LangGraph believes workflows are essentially a directed graph where state flows between nodes and conditional edges determine execution paths; this perspective led to complex persistence, event systems, and async mechanisms. SmolAgents takes a completely different philosophy: code is the clearest intermediate medium, and agents should directly generate and execute code rather than go through abstract tool interfaces. These three frameworks can all technically work, but their design philosophies are mutually incompatible.

Locking into a framework means your thinking will be shaped by that framework designer's assumptions. If you later develop different thinking — through your own practical experience or the field's breakthrough advances — switching frameworks may be more complex than starting from scratch. Migrating from SmolAgents to LangGraph isn't just a code rewrite; it's a complete thinking mode transformation, because the two frameworks' foundational assumptions are fundamentally incompatible.

### 2.2 The Cost of Early Lock-in in Rapidly Evolving Fields

Agentic AI is still changing rapidly; any breakthrough understanding could emerge at any time. AutoGen's transformation from v0.3 to v0.4 was essentially a complete rewrite, showing that even mature frameworks may face fundamental rethinking. Early lock-in not only creates technical debt but limits your ability to fully understand the field. When you're constrained by a framework's abstractions, you can't see the underlying real mechanisms; when new understanding emerges, you've already invested too much to pivot.

This problem doesn't exist in iOS development because the foundations of GUI programming have been stable for decades. MVC works because it's built on verified, unlikely-to-change foundations. But agentic AI's foundations are still in flux. Frameworks' high-level abstractions are bound to be fragile because they're built on assumptions not yet consolidated.

### 2.3 Frameworks Provide Limited Actual Value

From a short-term gains perspective, existing frameworks provide far less value than advertised. Building a complete agent system (LLM + tool protocol + multi-turn orchestration) takes only five minutes. This system contains all the core elements of agentic AI: a language model that can call tools, a protocol that defines tool interfaces, and a loop that manages multi-turn dialogue. Frameworks don't save that much effort — they actually add complexity when you need customization.

Worse, many frameworks have over-abstraction problems. When you need to connect existing interfaces or do customization work (very common in enterprise environments), you often have to trace through eight layers of abstract interfaces to find the location needing modification. LangChain is infamous for this: you want to make a simple change but find yourself in a deep class inheritance tree, each layer adding new abstractions. This is a classic failure pattern in rapidly evolving fields — the framework's high-level abstractions replace the builder's intuition and end up becoming an obstacle.

### 2.4 The Fundamental Difference: Framework vs. Library

A key distinction needs to be made. Not all agentic AI tools are "frameworks." pi-mono provides an instructive contrast: it's a library, not a framework. pi-mono only provides four basic tools (read, write, edit, bash), with a system prompt under 1000 tokens. Its design philosophy: "what's absent matters more than what's included" — the author explicitly rejected MCP support, sub-agents, plan mode, and other "hot" features because they increase context overhead or introduce black boxes.

Frameworks impose a worldview; libraries only provide tools. Frameworks say "this is how you should think about problems"; libraries say "here are tools you can use, how you use them is up to you." LangGraph is a framework; pi-mono is a library. This distinction is crucial because libraries give you choice while frameworks restrict it.

---

## 3. Application Criteria

### 3.1 When to Use Framework vs. Library

| Scenario | Use Framework | Use Library |
|----------|--------------|-------------|
| **Field maturity** | Foundational concepts are stable (e.g., iOS GUI) | Field is still rapidly evolving (e.g., Agentic AI) |
| **Team size** | Large team needs unified thinking mode | Small team or personal project |
| **Customization needs** | Low (framework's defaults are sufficient) | High (need to frequently modify underlying logic) |
| **Learning curve** | Willing to invest time learning framework concepts | Want to get started quickly, deepen gradually |
| **Long-term stability** | Framework's major versions won't change | Can accept changes in underlying implementation |
| **Integration complexity** | Integration within the framework is simple | Need to connect multiple external systems |

### 3.2 Decision Criteria

Before choosing a framework, ask yourself:

1. **Are the field's foundational concepts stable?** If no, the framework's high-level abstractions will quickly become outdated.
2. **Do I understand the framework's core assumptions?** If you can't clearly articulate the framework author's worldview, you're not ready to be locked in.
3. **If I need to change my thinking, what's the migration cost?** If migration cost is high, the risk of choosing a framework is large.
4. **Does the framework provide AI-friendly documentation?** If framework documentation can't be directly understood and used by AI tools (like Cursor), its value in the AI era is significantly reduced.
5. **Can I quickly build a prototype without the framework?** If yes, the framework's value is limited.

---

## 4. Traps and Insights

### 4.1 The "Eight Layers of Abstraction" Nightmare

With an over-abstracted framework, a simple change becomes a nightmare. You want to change a tool's behavior, but that tool is wrapped in a class that inherits from another class that depends on a third class... you eventually find you need to understand eight layers of abstract interfaces to find the location that actually needs changing. This wastes time and leaves your understanding of the framework fragmented.

This problem is especially severe in rapidly evolving fields because framework designers can't foresee all use cases. Their abstraction assumptions quickly become outdated, and you're trapped in those outdated assumptions. pi-mono's author explicitly criticized this: "over-abstraction is a failure pattern in high-velocity fields."

### 4.2 The "Five-Minute Prototype" Insight

Building a basic agent system takes only five minutes. This fact matters: it shows the framework's value is primarily not in saving initial development time, but in providing a "best practices" template. But in rapidly evolving fields like agentic AI, "best practices" themselves are uncertain. The framework author's best practices may be outdated in six months.

This means: rather than relying on a framework's "best practices," start from first principles and build systems yourself. The additional cost is small (basic systems are simple) but the benefit is large (you maintain full flexibility and depth of understanding).

### 4.3 The "Builder Mindset" Transformation

Frameworks encourage a passive tool-user mentality: learn the framework's API, think the framework's way, accept the framework's limitations. But the AI era needs builder mindset: when existing tools don't meet needs, you should be able to quickly build your own tools. This mindset shift is critical.

pi-mono's design embodies this: it provides a minimal tool set, then encourages users to extend functionality through Extensions (TypeScript modules) or Skills (markdown files). When an agent needs new capabilities, it can read existing extension code, write a new extension, and have it take effect immediately. This is a shift from "using frameworks" to "building your own tools."

### 4.4 Missing "AI-Friendly Documentation"

Existing agentic AI frameworks don't provide documentation specifically designed for AI. LangGraph, AutoGen, SmolAgents' documentation is all written for humans, full of natural language ambiguity and implicit assumptions. When AI tools (like Cursor) try to use these frameworks, they must do extensive trial and error because the documentation's information isn't precise enough.

In contrast, pi-mono's tools are code, and documentation is code comments and README. This lets AI directly read and understand without extra explanation. A key design insight: in the AI era, a tool's usability depends not just on whether humans can understand it, but whether AI can.

---

## 5. Related Axioms

**A09: Builder's Mindset is a Moat** — Framework selection decisions should be based on whether you have the ability and willingness to be a builder. Choosing a framework means giving up builder flexibility; maintaining a library approach preserves builder power.

---

## 6. Practice Recommendations

### 6.1 How to Make Framework Choices in the Agentic AI Field

1. **Start from first principles**: don't jump to frameworks. First understand agent core concepts: LLM, tools, multi-turn orchestration. Gradually build your own system using agentic programming tools like Cursor. This process itself is learning.

2. **Stay framework-neutral**: before the field stabilizes, don't deeply depend on any framework. If you must use a framework, choose those providing minimal abstraction (like pi-mono) rather than those imposing worldviews (like LangGraph).

3. **Reassess periodically**: ask yourself once every three months: is my current framework choice still reasonable? What new understanding has the field gained? Am I constrained by the framework's limitations?

4. **Invest in transferable knowledge**: don't just learn framework APIs — learn agentic AI's foundational concepts. This knowledge is useful in any framework, while framework APIs keep changing.

5. **Embrace builder mindset**: when frameworks don't meet needs, don't try to force-fit the framework — build your own tools. In the AI era, this becomes especially simple because AI can help you rapidly prototype.

### 6.2 When to Consider Using a Framework

Only when all of the following conditions are met is it worth considering using a framework:

- The field's foundational concepts are stable (at least 2-3 years without fundamental change)
- The framework's major versions remain stable (no frequent large changes)
- Your team is large enough to need unified thinking for coordination
- The framework's "best practices" genuinely accelerate development significantly
- The framework's documentation is clear enough for AI tools to understand

In the agentic AI field, none of these conditions are currently met. So now is not the time to choose a framework.

---

## 7. Summary

Framework choice is a long-term commitment that affects your thinking mode, learning path, and adaptability. In rapidly evolving fields, this commitment is high-risk. Agentic AI is still rapidly evolving; foundational concepts are still consolidating; any framework's worldview may prove incomplete or wrong in the near future.

The wisest approach: stay framework-neutral, start from first principles, use libraries not frameworks, embrace builder mindset. The cost is low (basic systems are simple), the benefit is high (you maintain full flexibility and depth of understanding). When the field eventually stabilizes, framework value will truly materialize — and by then you'll have enough knowledge and experience to make an informed choice.

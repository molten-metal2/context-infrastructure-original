---
id: axiom_docs_long_term_memory_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# A05: Docs as Long-Term Memory

## 1. Core Axiom

As projects and agent teams expand, the context window limit becomes the biggest bottleneck. Documentation is not just a deliverable — it is the shared long-term memory system for AI and humans alike. It keeps intent stable across multiple iterations, preventing the context amnesia that causes repeated mistakes, self-contradictions, and loss of global design understanding. In AI-assisted development, documentation-driven development is the key to breaking through scale limits — it converts a short-term context window into a persistent, versionable, diff-able long-term asset.

## 2. Deep Derivation

### 2.1 The Short-Term Memory Limit of the Context Window

Modern AI models' context windows are essentially a "7-second memory goldfish." They can remember code, decisions, and history within the current conversation, but once context is truncated — whether because the conversation is too long, a new session starts, or simply from task switching — that information is completely gone. This limit isn't obvious in small projects (hundreds of lines of code), but becomes fatal when the codebase exceeds 5000 lines.

In practice, this manifests as three typical failure modes. The first is **spatial dimension forgetting**: AI modifying file A has no visibility into file B's existing identical functionality, so it reimplements it, creating code duplication and logic conflicts. Not because AI is stupid — the context window's auto-construction rules simply didn't include file B. The second is **temporal self-contradiction**: AI fixed bug A in the first iteration, but after several rounds of debugging, when the fix disappears from context, AI forgets why the fix was needed and reverts it, bringing bug A back. The third is **loss of global perspective**: especially when inheriting an existing codebase, AI lacks high-level design understanding of the whole system, leading it to prefer rewriting a feature rather than understanding and reusing existing code.

All these problems point to the same root cause: AI relies on the context window as its only memory mechanism. Simple refactoring (splitting code into smaller pieces) only alleviates local problems — it can't fundamentally solve the challenge of insufficient global design understanding.

### 2.2 Documentation-Driven Development: Building Long-Term Memory for AI

The core idea of documentation-driven development is simple: not only have AI write code, but also maintain documentation. This documentation is not after-the-fact comments, but the project's "brain" — recording external behavior, product decisions, technical framework, high-level design, and historical attempts and lessons. When AI writes code, it can first read the documentation to quickly gain a global perspective, rather than stuffing all source files into the context window.

More importantly, this documentation becomes an asset that can be referenced, versioned, and diffed. Unlike opaque heartbeat summaries (which may be rewritten or "forgotten"), documentation is explicit, controllable, and traceable. When you need to review why a decision was made, or why an approach was abandoned, the documentation is there. This explicitness itself improves work quality — it forces AI and humans to make implicit knowledge explicit, a process that often reveals problems not previously considered.

In practice, documentation-driven development workflow is: update documentation → update code to align → run checks → git records history. The key is treating documentation as a first-class deliverable, not an afterthought. When AI makes major changes, it should update the documentation first, then modify code according to the documentation, ensuring code and documentation remain consistent. Doing this makes documentation itself a "design review" process — before code is written, the design has already been examined.

### 2.3 Shared Memory in Multi-Agent Systems

In multi-agent systems, documentation becomes even more critical. When you have a planning agent (like o1) and an execution agent (like Claude), they each have independent context windows. If they only communicate through conversation, the planner's instructions are easily lost during the executor's multi-round debugging. The solution: introduce a shared Scratchpad document as a communication bus between the two.

The planner records current tasks, strategy, known difficulties, and progress in this document. The executor updates results and feedback when completing each feature or hitting a pitfall. This way, the planner can check current status at any time without pulling all the executor's details into its own context. The executor can focus on specific work without being disrupted by high-level decisions. The power of this pattern: it preserves instructions and progress across all agents without stuffing every detail into every agent's context — a single source of truth spanning all agents.

But multi-agent systems also bring new challenges: how to maintain consistency among multiple agents. When two agents simultaneously read and write the same document, conflicts may arise. The solution comes from multi-person collaboration software experience: introduce locking mechanisms, automatic merge strategies, and diff analysis.

### 2.4 From Static Documents to an Evolving Memory System

Initial documentation-driven development may look simple: write a design doc, then implement according to it. But in actual AI collaboration, the documentation itself continuously evolves. This evolution reflects a deeper shift: from treating documentation as "requirements specification" to treating it as a "living memory system."

In this evolving memory system, there are three key roles. The **Observer** monitors the project's daily progress, recording new findings, pitfalls, and attempted approaches. The **Reflector** periodically reviews these observations, distilling patterns of long-term value and updating core design documentation. The **Promoter** pushes these updates to all relevant agents, ensuring they all have the latest knowledge. This three-layer structure ensures the memory system captures both daily details and long-term patterns.

The value of this evolving memory system: it records not just "what we did," but "why we did it this way" and "what we learned." When a new agent joins the project, it can see not just the current code but how it evolved, why certain decisions were made, and which approaches were tried and failed. This sense of history lets new agents integrate faster and avoid repeating mistakes.

### 2.5 From Prompt Engineering to Context Architecture

Previously, we viewed prompts as "instructions" — the more cleverly you wrote them, the better AI executed. In the documentation-driven development framework, the role of prompts fundamentally shifts. It's no longer a standalone instruction, but a "key" to unlock a larger "world" constituted by documentation.

The deep implication: we shift from "finely crafting prompts" to "building immersive context." AI doesn't reason from zero — it tries to become the collaborator you'll accept by inhabiting your history, style, rhythm, tone, preferences, and structural fragments. When this context is sufficiently rich and real, AI will naturally emerge smarter capabilities within it. This is "context-driven emergence" — awakening AI's latent capabilities through building complex contextual spaces, not through better instructions.

In this new paradigm, you're not "assigning tasks to AI" — you're "building a world where AI can become smart." The document you write is not a question, but an environment for AI to operate in. This environment includes the project's design documentation, key technical decisions, known pitfalls, acceptance criteria, and even your working style and aesthetic standards. Once AI is immersed in this environment, it can understand your implicit expectations and make decisions more aligned with your intent.

## 3. Application Criteria

**When to apply**: Multi-day work, multi-agent collaboration, repeatedly returning to the same problems, or repositories large enough that "remembering through chat" has already failed. Especially when you find yourself repeatedly explaining the same design decision, or AI is contradicting itself across iterations — that's a signal you need documentation-driven development.

**How to practice**: Maintain continuously evolving design docs and scratchpads, treating documentation as a first-class deliverable. Establish a "update docs → update code → run checks" workflow, backed by Git history. For multi-agent systems, mandate shared documents as the communication channel, not conversation. Periodically review documentation and distill observations of long-term value into rules.

## 4. Traps and Insights

### 4.1 The "Save Everything" Trap

A common misconception: since documentation is long-term memory, save all information. This causes documentation to become an undifferentiated information dump, full of stale, low-value, mechanically repetitive content. When AI needs to extract useful information from documentation, it gets drowned in noise. Declining information density directly degrades AI's comprehension — it needs more context to filter useful information, worsening the context burden.

The correct approach: consciously perform "garbage collection." Not all observations are worth saving. An effective filter: if this piece of information won't have any reuse value for the project in the next 3 months, discard it decisively. Quality documentation should be refined, targeted, and directly actionable for AI.

### 4.2 Static Docs vs. Evolving Memory

Another trap: treating documentation as a "frozen specification." You write a design doc at project start, then never update it. Documentation and code gradually diverge; eventually documentation becomes stale and untrustworthy. When AI reads stale documentation, it gets misled and makes decisions inconsistent with current project state.

Truly valuable documentation is living and evolving. It updates with project progress, reflecting the latest design decisions and lessons learned. In multi-agent systems, this evolution process becomes even more important — new agents need to quickly understand the project's current state, not be misled by outdated documentation. Documentation update frequency should match the pace of project change.

## 5. Related Axioms

- **A01: Ask-Do Paradigm** — Documentation-driven development is the foundation of ask-do. Clear documentation defines "done," enabling AI to iterate autonomously.
- **A03: IC to Manager Mindset Shift** — Maintaining documentation is a management skill, not a programming skill. It requires clearly defining problems, decomposing tasks, and providing sufficient context.

## 6. Practice Recommendations

**Immediately actionable**:
1. Write a simple design doc for your current project, including background, key decisions, known pitfalls, acceptance criteria.
2. Set up a Scratchpad to record current difficulties, attempted approaches, and test results.
3. When assigning tasks to AI, have it read the documentation first, then start working. Notice how this changes its understanding and output quality.
4. Periodically review documentation, delete outdated content, distill patterns of long-term value.

**Long-term mindset shifts**:
- Stop treating documentation as after-the-fact comments; start treating it as the project's "brain."
- Stop expecting AI to automatically understand your implicit expectations; start making your knowledge explicit.
- Stop using conversation as the only communication channel between agents; start using documentation as the single source of truth.
- Stop writing documentation once and freezing it; start maintaining a living, evolving memory system.

When you see AI reduce self-contradictions because of clear documentation, or multiple agents collaborate more smoothly because of shared documentation, you'll understand: documentation-driven development is not just a technical practice — it's a fundamental mindset shift. It transforms AI from a "clever code generator" into a true "long-term collaborator."

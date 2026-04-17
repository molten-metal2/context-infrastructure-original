---
id: axiom_context_isolation_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# T03: Context Isolation is Multi-Agent Value

## 1. Core Axiom

Multi-agent leverage comes from information domain isolation (independent contexts + shared scratchpad) — not from mimicking org charts. The purpose of isolation is not division of labor, but enabling each agent to make better decisions in a clean information environment.

## 2. Deep Derivation

### Cognitive Load and Context Competition

The reason Cursor falls into loops (reintroducing bug B while fixing bug A) is that planning and execution details compete for attention in the same context window. When a single model simultaneously carries high-level planning and low-level implementation, it must first filter out what's actually useful for planning from a messy pile of information before making decisions — an enormous cognitive burden. The reverse also holds: if the model dives into execution first, it easily forgets what the planner said amid a sea of execution details, or can't find focus. Result: neither planning nor execution is done well — failing both sides.

Separating Planner and Executor — even without switching to a stronger model — immediately reduces cognitive load and error rates. The Planner can focus on global decisions, verification, and reflection; the Executor can concentrate on low-level implementation and debugging. This simple layering lets each role work in a relatively clean information environment, making better decisions. The key: isolation isn't for mimicking org charts — it's to make information flows manageable.

### Persistent State and the Amnesia Problem

But separating roles alone isn't enough. If Planner and Executor still communicate through conversation, they face a fatal problem: as soon as the context window grows or gets truncated, the Planner's instructions are completely gone. For example, if the Planner said "remember to run a version compatibility test" and the Executor debugs through several rounds until Cursor truncates the context window, that instruction simply disappears. Since it's not in the Executor's context window, the Executor will have no memory of it the next time. This is like a company where management and execution are both busy grinding away but nobody bothers to write documentation — the execution layer has no way to track progress, relying entirely on the boss to remind them. The boss can't remember technical details and keeps asking the same questions.

The solution: mandate a shared Scratchpad document. Any analysis, test results, bugs encountered, conclusions from discussions — all go in this file. This way, the Planner can check current difficulties and progress in the document at any time, and can leave new task instructions; the Executor updates results and feedback after completing a feature or hitting a pitfall, and the Planner reads it without forgetting. By turning the conversation channel into a persistent notebook, we largely solve the LLM context loss problem. Even if the conversation refreshes, just reference the document again. The probability of amnesia and falling into the same pit drops dramatically. This isn't just an engineering trick — it transforms fragile chat into a persistent state machine.

### Over-Engineering and the Need for Constraints

A stronger Planner (like o1) brings deeper thinking but also raises the risk of over-engineering. An experienced senior engineer validates on small-scale data before deploying to large-scale data, saving a lot of debugging time. But an unconstrained Planner tends to debug directly on final large-scale data from the start, or design a small program into a Concurrent Large-Scale Platform, making the process extremely bloated. This is like bringing in a famous consulting firm — the consultants, to show how smart they are, produce an elaborate but bloated plan. Everyone below works hard but it's useless for the actual business goal and won't necessarily improve efficiency.

Therefore, isolation must be paired with constraints and explicit verification. Use prompting to give the Planner a "Founder Mindset" — don't always think about building the industry's most powerful platform in one step. Instead, bias for action: seize any opportunity, first produce a simple prototype, validate feasibility, then gradually add more features. Especially when the Planner assigns tasks to the Executor, explicitly state the necessity and verification method for each step. Also let the Executor raise questions in the document's feedback section — if the plan seems too complex, challenge the Planner to reconsider whether it's really necessary or to break it down further.

### Cross-Validation and Abstract Thinking

When contexts stay clean, multi-agent systems can do real cross-validation and abstract thinking — not drown in each other's noise. A clean Planner context means it can see the global history of decisions and verification results without being buried in execution details. A clean Executor context means it can focus on the current task without being distracted by past planning discussions. This isolation lets both agents make high-quality decisions in their respective information domains, then coordinate effectively through the shared Scratchpad. Result: the system both makes well-considered plans and executes precisely — without compromising either.

## 3. Application Criteria

**When to use**:
- Tasks simultaneously requiring macroscopic planning and low-level editing/debugging
- When agents start looping/regressing due to context overload
- Long-horizon tasks that span multiple context window truncations
- When planning and execution have different failure modes (planning fails in direction, execution fails in details)

**How to practice**:
1. Define roles by information domain (Planner, Executor, optional Evaluator) — not by org structure
2. Provide independent contexts for each role, explicitly specifying what information each should see
3. Mandate a shared scratchpad to record goals, decisions, test results, and next actions
4. Design clear handoff artifacts: Planner outputs verification criteria and decomposed plans; Executor outputs execution results and feedback
5. Conduct explicit acceptance checks in the scratchpad periodically, not relying on implicit understanding

## 4. Traps

**Trap 1: Isolation becomes silos**. If Planner and Executor contexts are completely isolated without effective communication mechanisms, they become two independent systems working at cross-purposes. The Scratchpad must be alive and regularly updated — not a dead document.

**Trap 2: Over-designing handoff artifacts**. Trying to ensure perfect communication through complex handoff protocols actually increases system complexity. The best handoff artifacts are simple, verifiable, and human-readable.

**Trap 3: Isolation as excuse for shirking responsibility**. The Executor can't use "that's not in my context" as an excuse to ignore obvious problems. Isolation is for improving efficiency, not avoiding responsibility.

**Trap 4: Ignoring isolation costs**. Multi-agent coordination overhead is real. Only when task complexity is high enough, or a single agent's context genuinely becomes a bottleneck, does isolation's benefit exceed its cost.

## 5. Related Axioms

- **T02 Results Certainty**: isolation's purpose is to enable each agent to better verify its own output, not to guarantee correctness through micromanagement.
- **T05 Cognition is an Asset**: isolation lets the Planner focus on capturing cognition (understanding, verification criteria, decision rationale) without being buried in execution details.
- **T06 Dependency Topology**: isolation granularity should be determined by information dependency relationships, not arbitrary task splitting.
- **T07 Isolate-Process-Verify Loop**: context isolation is this loop's foundation: Planner isolates to collect facts and plan; Executor isolates to process; shared Scratchpad is the verification interface.

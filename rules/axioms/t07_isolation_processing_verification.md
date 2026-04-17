---
id: axiom_isolation_processing_verification_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# T07: Isolate-Process-Verify Loop

## 1. Core Axiom

For complex or high-risk operations, use a three-stage closed loop: **Collect** (read-only fact collection) → **Process** (repeatable sandbox execution) → **Verify** (human gate, then publish). Each stage has explicit entry/exit criteria; earlier stages never write.

## 2. Stage Definitions

### Stage 1: Isolate (Read-Only Fact Collection)

Goal: establish ground truth before making any changes.

Key constraints:
- **Read-only**: no writes, no mutations, no side effects
- **Comprehensive**: don't shortcut; collect all information needed for the decision
- **Separable**: this stage's output (facts and context) should be fully serializable — storable, shareable, reviewable

Why this matters: most disasters don't happen during processing — they happen because processing started from false premises. A migration that fails halfway because a dependency wasn't noticed. A refactor that corrupts data because the schema wasn't fully understood first. The Isolate stage exists to ensure you know what you're dealing with before touching anything.

### Stage 2: Process (Repeatable Sandbox Execution)

Goal: execute the operation in a controlled, reversible, repeatable environment.

Key constraints:
- **Sandboxed**: changes are isolated from production until explicitly promoted
- **Repeatable**: if interrupted, you can restart from the beginning without side effects
- **Observable**: every operation is logged; failures produce useful artifacts for diagnosis
- **Atomic where possible**: prefer operations that either fully succeed or fully fail, over partial states

Why this matters: the sandbox lets you see what "done" looks like before committing. You can validate outputs, catch errors, and abort without cost. Repeatability means failed attempts aren't disasters — they're learning.

### Stage 3: Verify (Human Gate + Publish)

Goal: confirm results meet acceptance criteria before making changes real/permanent.

Key constraints:
- **Explicit acceptance criteria**: from Stage 1, you should have defined what success looks like
- **Human checkpoint**: for high-risk operations, a human reviews Stage 2's output before promotion
- **Atomic promotion**: the "publish" step (database write, deployment, merge) should be a single, reversible transaction where possible

Why this matters: automated checks catch most errors, but a human checkpoint before irreversible actions provides a final safeguard. The goal isn't to be slow — it's to ensure the cost of a mistake is always recoverable.

## 3. Why Three Stages?

The separation isn't bureaucratic overhead — each stage exists because it has a fundamentally different risk profile:

| Stage | Risk | Reversible? | Who owns it? |
|-------|------|-------------|-------------|
| Isolate | Low — reading can't break things | Yes | AI |
| Process | Medium — changes in sandbox | Yes | AI |
| Verify | Low — read + decision only | N/A | Human |
| Publish | High — real-world changes | Maybe | Human |

By separating stages, you match risk tolerance to action type. Low-risk stages can move fast without approval. High-risk stages require explicit gates. Mixing them means either going too slow everywhere or going too fast where it matters most.

## 4. Application Criteria

### When to Use

- Any operation that's partially irreversible (database migrations, bulk deletes, API changes)
- Any operation where starting from false premises is costly (large refactors, schema changes)
- Any operation involving external dependencies you don't control (third-party APIs, shared databases)
- Multi-step AI pipelines where failures cascade

### When Not to Use

- Fully reversible, low-stakes operations (writing a new file, drafting a document)
- Rapid prototyping where the cost of breaking something is intentionally low
- When the "sandbox" would require more infrastructure than the operation itself

### How to Scale the Loop

The loop can be lightweight or heavyweight depending on stakes:

- **Lightweight** (personal project, reversible): Isolate = read the file; Process = make edits; Verify = check the diff
- **Standard** (team code, production data): Isolate = read + document dependencies; Process = staging environment; Verify = PR review + automated tests
- **Heavyweight** (irreversible, high-stakes): Isolate = full audit with signed-off report; Process = parallel dry-run with comparison; Verify = multi-person review + rollback plan

## 5. Common Failure Modes

### Skipping Isolate

"I know this system well enough" is the most dangerous phrase in engineering. The Isolate stage exists precisely because systems surprise you. Skipping it to save time is how you produce the kind of incident that costs ten times as much to recover from.

### Leaky Sandbox

If the Process stage has side effects (writes to production, sends emails, charges cards), the sandbox is broken. Audit all side effects explicitly; mock or block any that touch real resources.

### Rubber-Stamp Verify

A Verify stage that always approves immediately is worse than no Verify stage — it creates false confidence. The gate must be real. If reviewers don't have time to actually verify, either reduce scope or automate more of the acceptance checks.

### Missing Rollback Plan

Before any Publish step, ask: "If this goes wrong in the first five minutes, what's the rollback?" If you don't have a clear answer, don't publish yet.

## 6. Relationship to Other Axioms

- **T02 Results Certainty**: Verify stage is where acceptance criteria live; T07 provides the structural container
- **T03 Context Isolation**: Isolate stage is where context gets collected and bounded; T03 tells you how to structure that context
- **V01 Responsibility Cannot Be Delegated**: the human gate in Verify is where non-delegatable accountability lives
- **V02 Verifiability**: the entire loop is built around the premise that outputs must be verifiable before they're real
- **T04 Data Over Opinion**: Isolate stage produces data; Verify stage uses data to make decisions

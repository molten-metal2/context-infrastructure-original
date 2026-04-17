---
id: axiom_results_certainty_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# T02: Results Certainty Over Process Certainty

## 1. Core Axiom

First define what "correct" means and verify it; don't try to make AI reliable by micromanaging every step.

## 2. Deep Derivation

### 2.1 The Ceiling of Process Certainty

Traditional programming confidence comes from process certainty: every line of code is under your control, every branch and edge case has been designed. This certainty is tangible — it's the core capability trained over years. But this pattern encounters fundamental problems in AI systems.

When you try to constrain AI behavior through rules, you find yourself in an endless defensive programming loop. One rule fixes one problem but introduces new problems in other situations. You add more rules for edge cases, but edge cases are infinite. Ultimately, you find yourself maintaining more rules than product logic. In an AI translation project: chunking, retries, glossaries, checkpoint recovery, Chinese character detection, timeout handling — each defensive rule became the system's primary source of complexity, yet it could never cover all situations.

Process certainty's ceiling is determined by how many edge cases you can imagine. In AI systems, edge cases are infinite because AI behavior is inherently non-deterministic. You can never fully constrain it with rules.

### 2.2 The Closed Loop of Results Certainty

Results certainty represents a completely different approach: rather than specifying the process, define a clear target state and let the system find its own way there. The key: building a closed loop — execute → observe → verify → correct.

When I handed translation tasks to Claude Code, this loop truly became possible. Claude Code's basic unit of operation is files, which have state and are persistent. This means AI can see what it previously did, run validation scripts to check results, and adjust based on feedback. Not a one-shot API call — an iterative, self-correcting process.

When I defined what "translation complete" meant — correct format, no residual Chinese characters, consistent terminology — I could encode these criteria as executable checks. AI not only had to complete the translation but also run these checks, see failure messages, and fix problems itself. This process repeats until all checks pass. The key shift: I no longer need to anticipate every possible failure mode; I only need to define what success is.

This principle also has deep cost structure implications. In traditional programming, code execution is nearly free but labor is expensive, so we invest heavily in designing perfect logic. In the AI era, inference costs are rapidly declining. Multiple attempts, checks, and corrections often cost less than writing defensive rules for every long-tail failure mode.

### 2.3 Making Acceptance Criteria Explicit

Results certainty's prerequisite is the ability to clearly define "done." This sounds simple but is actually the biggest bottleneck. Most failures aren't because AI isn't smart enough — they're because AI doesn't know what "done" means.

A useful analogy: imagine assigning a task to an amnesiac intern. No background knowledge, no idea what was discussed before, no idea about your implicit expectations. They can only see the instructions given to them this one time. If you want them to reliably complete the task, you must write acceptance criteria extremely clearly — clear enough that they can judge whether they've completed it based on these criteria.

This is exactly how Claude Code works. When I say "translate this file, then run this Python script to check for residual Chinese characters, fix any you find" — I'm turning implicit expectations into explicit, verifiable criteria. This shift itself is the biggest lever.

### 2.4 Architecture Over Rules

When systems underperform, our first reaction is "the model isn't good enough" or "we need more rules." But many failures actually stem from poor architectural design. Wide Research is instructive: rather than demanding a single AI call to perfectly execute a complex task, decompose the task into multiple small steps, each with clear acceptance criteria. Not model magic — a management fix.

The same principle applies to translation. When API calls "coasted" on long text, I used to think it was a model problem. But actually it was an architecture problem: long outputs degrade instruction-following. The solution wasn't demanding a "smarter" model but changing the architecture — having AI translate chapter by chapter, each chapter with clear input and output, each independently verifiable.

## 3. Application Criteria

### When to Use

Results certainty applies to any task whose output can be checked:

- **Formatting tasks**: code generation, document conversion, data cleaning — all have clear success criteria
- **Verification tasks**: checking whether specific conditions are met (no residual Chinese, tests pass, spec compliance)
- **When guardrail rules start outnumbering product logic**: this is a signal to shift to results certainty

### How to Practice

1. **Write acceptance criteria first**: don't say "generate high-quality code" — say "code must pass all unit tests, coverage > 80%, no security warnings." Turn implicit expectations into explicit, measurable criteria.

2. **Solidify criteria into executable checks where possible**: Python scripts, unit tests, linters, regex — anything that can be automatically verified should be automated. This way AI can run checks itself, see failures, and fix them.

3. **Let agents choose their methods and iterate**: don't specify how AI should do it; only define what success is. AI may use regex, NLP, or other methods. As long as the final result meets the criteria, it's reliable.

4. **Build feedback loops**: ensure AI can see verification results and adjust based on failure messages. This closed loop is the core of results certainty.

## 4. Traps and Boundaries

### When Not Applicable

- **Acceptance criteria can't be defined**: if success is inherently subjective (creative writing), results certainty is very difficult
- **Extremely high real-time requirements**: if verification causes unacceptable delay, may need to accept higher risk
- **Cost-benefit mismatch**: if verification cost far exceeds failure cost, may not be worth the investment

### Common Traps

1. **False acceptance criteria**: defining criteria that look clear but are actually vague. "Good code quality" is not a criterion; "passes all tests with complexity < 10" is.

2. **Verification blindness**: verification rules themselves have flaws, causing outputs that pass verification to still fail. Periodically review verification rules to ensure they're measuring what you care about.

3. **Over-verification**: designing overly complex verification processes for low-risk tasks, causing efficiency decline. Verification should match risk level.

4. **Trust drift**: gradually relaxing verification standards over time until the system becomes unreliable. Requires periodic review and recalibration.

## 5. Relationship to Other Axioms

- **A04 Reliability is a Management Problem**: results certainty is the core method of reliability management
- **V02 Verifiability is the Foundation of Trust**: results certainty depends on clear acceptance criteria and executable checks
- **T07 Isolate-Process-Verify Loop**: results certainty is the verification phase of this loop
- **T01 Infrastructure Over Components**: results certainty needs a runtime supporting feedback loops (like Claude Code)

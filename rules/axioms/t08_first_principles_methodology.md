---
id: axiom_first_principles_methodology_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# T08: First Principles Methodology Design

## 1. Core Axiom

Before adopting any framework, methodology, or best practice: restate the problem from first principles (uncertainty, constraints, success criteria). Ask whether the framework actually solves your problem — or whether it solves a different problem that resembles yours.

## 2. Deep Derivation

### 2.1 Frameworks as Compiled Opinions

Every methodology encodes assumptions about the world. Agile assumes requirements are uncertain and discovery matters more than upfront planning. Waterfall assumes requirements are stable and coordination cost is low. TDD assumes tests catch regressions better than manual review. None of these is universally true.

When you adopt a methodology without first-principling it, you inherit its assumptions. If your situation matches those assumptions, great. If it doesn't, you'll spend enormous energy fighting the methodology rather than solving your problem. Most "Agile isn't working here" situations are actually "Agile's assumptions don't match our constraints" situations — but nobody noticed because the assumptions were never surfaced.

### 2.2 The First-Principles Restatement

Before selecting or designing a methodology, force yourself to answer:

1. **What is the core uncertainty?** What is actually unknown that needs to be discovered or decided?
2. **What are the hard constraints?** Time, budget, team size, regulatory, technical debt — what can't change?
3. **What does success actually look like?** Not "ship features" — what specific, measurable condition would make you confident you've succeeded?
4. **What's the failure mode we're most afraid of?** Understanding this shapes which risks to hedge.

Once you have clear answers, you can evaluate methodologies against them. "Does this framework help us manage the specific uncertainty we have, within our actual constraints, toward our actual success criteria?"

### 2.3 Framework Fit vs. Framework Prestige

Methodologies have prestige. Using TDD signals technical seriousness. Using Agile signals modern thinking. Using OKRs signals organizational maturity. These signals matter in social contexts — but they're irrelevant to whether the methodology solves your problem.

The trap: choosing a methodology because it signals competence, rather than because it fits the problem. This is especially common with AI tools. "We should use LangChain" often means "LangChain is what sophisticated teams use" rather than "LangChain specifically addresses our bottlenecks."

The counter-question: "What would we lose if we didn't use this?" If the answer is mainly social signal, the methodology might not actually fit.

### 2.4 Emergent vs. Designed Methodology

Sometimes the right answer is to design your own methodology from first principles, rather than adopting an existing one. This sounds expensive, but the cost calculation is different than it appears:

- Adopting a fitting methodology: low upfront cost, low ongoing friction
- Adopting a misfit methodology: low upfront cost, high ongoing friction (fighting assumptions)
- Designing from first principles: medium upfront cost, low ongoing friction

For novel situations — like teams building AI pipelines for the first time — existing methodologies often don't fit because the underlying assumptions (about testing, about reversibility, about human vs. machine work) are different. In these cases, design is cheaper than fighting.

### 2.5 The Axiom vs. The Framework

Axioms (this library) are not methodologies. They're distilled observations about how things work — the "why" beneath the "how." Methodologies are implementations of axioms.

For example: "Isolate-Process-Verify Loop" (T07) is an axiom. "Use staging environments and PR reviews" is a methodology that implements that axiom. The methodology is correct in many contexts. But in some contexts (low-stakes rapid prototyping) a lighter implementation of the same axiom is more appropriate. First-principling ensures you stay attached to the axiom, not the methodology.

## 3. Application Criteria

### When to Apply

- Before adopting any new methodology, tool, or process
- When an existing methodology is producing friction and you're not sure why
- When entering genuinely novel territory where established practices may not apply
- When team members disagree about methodology — usually a sign of different implicit assumptions

### How to Practice

1. **Write down your first-principles statement**: three sentences on uncertainty, constraints, and success criteria. If you can't write it, you don't understand the problem well enough to choose a methodology.

2. **Evaluate methodologies against it**: for each methodology you're considering, ask "what problem was this designed to solve?" Then ask "is that my problem?"

3. **Keep the axiom, interrogate the implementation**: if you're using a methodology that embodies a sound axiom, question whether the specific implementation is optimal for your context — don't throw out the axiom.

4. **Revisit regularly**: as constraints change, the optimal methodology changes. Don't lock in forever.

## 4. Common Traps

### 4.1 Methodology as Identity

"We're an Agile shop" makes methodology part of team identity, which makes it resistant to questioning. The team's identity should be around outcomes, not processes. Processes should serve outcomes; when they don't, they should change.

### 4.2 Cargo Culting

Copying surface practices from successful companies without understanding the underlying problems those practices were designed to solve. Google's eng practices work at Google's scale and context. They may be wrong at your scale and context.

### 4.3 Methodology Shopping

The opposite problem: constantly switching methodologies because none of them perfectly fit, without asking whether any of them can fit without first-principling the actual problem.

### 4.4 Mistaking Framework Criticism for Nihilism

"We shouldn't blindly follow Agile" ≠ "Agile has no value." Frameworks encode real insight; the insight is worth keeping even when the specific implementation doesn't fit.

## 5. Relationship to Other Axioms

- **A06 Framework Choice is Worldview Lock-in**: choosing a framework isn't just a technical decision — it shapes what problems you can see and solve. T08 is the complement: before locking in, first-principle whether the lock-in is warranted.
- **T02 Results Certainty**: first-principling always starts with success criteria. Results certainty can't work without knowing what "success" means.
- **M04 Active Management Over Tool Mentality**: methodologies are tools. Active management means consciously choosing and interrogating them, not passively adopting them.
- **X04 Design for Actual Use Case**: the same principle applied to methodologies as to systems — optimize for your actual problem, not the generic case.

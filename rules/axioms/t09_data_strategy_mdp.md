---
id: axiom_data_strategy_mdp_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# T09: Data Strategy and MDP (Minimum Data Product)

## 1. Core Axiom

In AI systems, data capture itself is the first-stage product. The competitive advantage comes from local accumulation and data sovereignty — not from which model you use or which framework you adopt. An MDP (Minimum Data Product) is the smallest system that captures the data flywheel without requiring a finished product.

## 2. Deep Derivation

### 2.1 Data as the Durable Moat

Models are commodities — they improve rapidly and are available to everyone. Infrastructure frameworks converge quickly. But proprietary data compounds. A dataset of your users' specific behaviors, edge cases, failure modes, and preferences is something no competitor can copy, no matter how advanced their model is. 

This inverts the typical startup thinking. The usual question is "which model/stack should we use?" The better question is "what data do we need to accumulate, and how do we start accumulating it now?"

### 2.2 The MDP Framework

An MDP is the minimum system that:
1. **Captures the relevant signal**: whatever user behavior, interaction, or outcome you need to learn from
2. **Stores it in a queryable form**: not just logs — structured enough to analyze
3. **Creates a feedback loop**: the captured data can be used to improve the system that produces it

An MDP is not:
- A full product with all features
- A perfectly designed data warehouse
- A comprehensive analytics platform

The MDP's job is to start accumulating data before the perfect product exists. This is often counterintuitive — it feels backwards to build the data infrastructure before the product is "done." But data compounds over time; the sooner you start capturing it, the bigger the advantage.

### 2.3 Data Sovereignty

Using third-party AI tools that consume your data through their APIs creates a subtle risk: your most valuable signal (user interactions, failure cases, edge cases) flows to their servers, improving their models. You don't retain it; they do.

Data sovereignty means designing your stack so that the valuable signal stays with you:
- Log AI interactions to your own storage
- Capture model outputs + user feedback pairs (not just one or the other)
- Own the evaluation data — what "good" and "bad" looks like in your domain

This doesn't require rejecting third-party tools — it requires being intentional about what you log and where.

### 2.4 The Compounding Flywheel

Data compounds through a flywheel:
1. Better data → better model performance (or better fine-tuning signal)
2. Better performance → more user trust → more usage
3. More usage → more data

But the flywheel requires a critical mass of data to start spinning. An MDP's purpose is to reach that critical mass as cheaply as possible. This is why you build the MDP before the full product — you're buying time on the compounding curve.

### 2.5 What to Capture

Not all data is equally valuable. High-value data categories for AI systems:

- **Hard cases**: interactions where the model struggled, failed, or needed correction
- **User corrections**: explicit or implicit feedback that the output was wrong
- **Edge cases**: rare inputs that stress-test model assumptions
- **Success signals**: what user behavior indicates that an output was genuinely useful (not just "they didn't complain")

Low-value data to avoid over-investing in:
- High-volume, low-signal interactions (generic queries with generic outputs)
- Data that's already available in public datasets
- Data that doesn't vary with your specific domain

## 3. Application Criteria

### When to Build an MDP

- Early in a new AI product, before the full feature set is defined
- When you're unsure what data will matter — build the capture first, figure out the use later
- When you're using a third-party model and want to create optionality for future fine-tuning or switching
- When your domain has genuinely proprietary patterns that won't show up in public training data

### How to Build One

1. **Define the signal**: what behavior/interaction/outcome do you need to learn from? Be specific.
2. **Build minimum capture**: the cheapest way to store that signal in a queryable form. Often a structured log to S3/GCS is sufficient.
3. **Design for feedback loops**: ensure you capture both the input and the eventual outcome, not just the model's output. You need to be able to label "was this good?" after the fact.
4. **Own the storage**: don't let the data only live in a third-party analytics tool.
5. **Review regularly**: data that's captured but never analyzed is worthless. Build a lightweight review habit.

## 4. Common Traps

### 4.1 Waiting for the Perfect Schema

The perfect data schema requires knowing exactly what questions you'll want to answer — which you don't know yet. Capture more than you need now, in a flexible format. You can always subset and transform; you can't retroactively capture interactions that already happened.

### 4.2 Confusing Data Volume with Data Value

More data isn't better if it's low-signal. A focused dataset of 1,000 hard cases is often more valuable than 1,000,000 generic interactions. Invest in capturing the right data, not the most data.

### 4.3 Ignoring Feedback Signal

Capturing model outputs without capturing whether those outputs were correct or useful produces a dataset you can't learn from. Always design for paired capture: output + eventual outcome/correction.

### 4.4 Treating Data Strategy as a Later Problem

"We'll build the data infrastructure once we have product-market fit" is backwards. Data compounds; starting late means permanently smaller advantage. Build the MDP first.

## 5. Relationship to Other Axioms

- **T05 Cognition is an Asset**: the MDP captures operational cognition — how the system behaves in practice — as structured data
- **T02 Results Certainty**: you need data to define and verify "correct" results; the MDP is the infrastructure that makes this possible at scale
- **A09 Builder's Mindset**: building your own data capture rather than relying entirely on third-party tools is a builder's choice that creates durable advantage
- **A10 Rapport Over Raw Intelligence**: accumulated domain-specific data is a form of rapport — it's what makes your AI system more capable in your specific context than a generic model

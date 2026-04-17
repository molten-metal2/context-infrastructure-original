---
id: axiom_x6_big_picture_system_analysis_2026
category: cross_domain
created: 2026-03-01
updated: 2026-03-01
---

# X06: Big-Picture System Analysis

## 1. Core Axiom

When facing complex systems, missing documentation, and scattered logic: find the biggest decision point first. Accumulate questions before seeking answers. Places that contradict your assumptions are the most valuable signals.

## 2. Deep Derivation

### Methodology Steps

1. **Find the biggest decision point first** — don't try to understand everything; grasp the main trunk first. Every system has one or a few core decisions that determine overall architecture and behavior. Finding them matters more than understanding the details.

2. **Keep asking questions and recording them** — questions themselves are clues; don't rush to solve them. Every question points toward some cognitive gap. The process of recording questions is itself the process of clarifying thinking.

3. **Aggregate questions to find cognitive confusion points** — multiple seemingly independent questions often point toward the same root cause. By aggregating questions, you can quickly locate the system's core confusion point.

4. **Focus on "places that contradict your assumptions"** — the most non-intuitive parts often hide the system's core or improvement opportunities. These places are worth exploring deeply.

### Relationship to Other Methods

This method complements progressive disclosure (coarse-to-fine) and documentation-first (understanding first, documentation follows). The "Data vs Opinion decision principle" in the original source file is already covered by T04 (Data Over Opinion). This axiom focuses on the methodology layer.

## 3. Application Criteria

Applicable scenarios:
- Facing unfamiliar systems or new domains
- Handling legacy codebases or complex architectures
- Projects with missing or incomplete documentation
- When needing to quickly build a full-picture cognitive model of a system

## 4. Relationship to Other Axioms

- **T04 Data Over Opinion** — the decision principles in the original source are covered by T04; this axiom focuses on the methodology layer
- **X02 Hypothesis-Driven Systematic Debugging** — both use hypothesis-driven approaches, but X02 focuses on debugging while this axiom focuses on system analysis
- **M02 Reverse Debug Mindset** — both accelerate cognition by narrowing the possibility space

---
id: axiom_data_over_opinion_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# T04: Data Over Opinion

## 1. Core Axiom

When measurement is available, use data and telemetry to support decisions — not opinions and narratives. Data is direct observation of reality; opinion is indirect inference about reality. The former can be verified and replicated; the latter is easily distorted by bias and memory.

## 2. Deep Derivation

### Signal Quality Determines Feedback Loop Tightness

In my own weight-management project, the weight signal was noisy and high-latency — actually rewarding gut-feeling decisions. Weight is influenced by hydration, digestion, hormonal cycles, and other factors, making a single measurement extremely low-information. Even looking at weekly averages means waiting seven days for one data point — you can't quickly connect "what I did" with "what happened." In this high-latency, low-SNR environment, the brain automatically fills gaps, using stories rather than evidence to explain results. Switching to a more sensitive proxy signal (blood glucose, one data point every five minutes) made causal relationships clear: how blood glucose responds after eating certain foods, how it drops after exercise. This tight feedback loop not only improved decision accuracy but dramatically increased iteration speed and motivation — the reward cycle compressed from seven days to five minutes.

This pattern applies in product development, QA checking, and personal habit optimization: choosing a fast-responding, highly relevant metric often drives behavior change better than choosing the "ultimate goal" metric.

### Data Turns Arguments into Experiments

In Labelbox re-annotation checks, manual sampling was fast but low-resolution and luck-dependent. Two people examining the same 100 samples could reach completely opposite conclusions — "annotation quality is great" vs "annotation quality is terrible" — because their samples happened to represent different distributions. After building a quick diff/visualization tool, decisions became full-coverage and reproducible: you could see every annotation error rather than guessing. This transforms "I think" arguments into "data shows" facts. In team decision-making, this transformation's value is enormous: the most persuasive person no longer wins — reality speaks.

### Funnel Analysis Forces Priority Ordering

Funnel analysis works because it forces you to locate the biggest dropout stage before investing effort, avoiding blind micro-optimization. If your conversion funnel loses 80% of users at step 2, optimizing step 5's user experience is wasted time — even if step 5's optimization is technically more interesting. Data forces you to face reality: wherever the bottleneck is, that's where to invest. This is closely related to M03 (quantified prioritization), but goes further: not only quantify priorities but validate your assumptions with actual dropout data.

### Low-Latency Metrics Improve Iteration Speed and Motivation

High-latency feedback not only reduces accuracy — it destroys team motivation. If you make an improvement and have to wait a month to see results, you'll constantly doubt your decisions during that month. But with a low-latency proxy metric (user click rate, API response time, annotation error rate), you can see feedback within hours and adjust immediately. This rapid iteration capability not only helps you find optimal solutions faster, but lets the team feel the real-time feedback of "we're making progress" — maintaining motivation.

## 3. Application Criteria

### When to Use

- **Product conversion decisions**: use funnel analysis to locate biggest dropout stages, not gut-feel about user pain points
- **QA/annotation checking**: use full-coverage diff or visualization tools, not manual sampling
- **Debugging**: use logs, metrics, reproducible tests — not "I tried it, seems fine"
- **Personal habit optimization**: choose low-latency proxy metrics (blood glucose, steps, focus time), not ultimate goal metrics (weight, health, sense of achievement)
- **Multi-step process bottleneck identification**: any system with multiple stages where the bottleneck is unclear should be measured before optimized

### How to Practice

1. **Select metrics**: find a fast-responding, highly relevant, easily measured metric. It doesn't have to be the ultimate goal, but must correlate with it.
2. **Build observation tools**: create the smallest possible dashboard, diff tool, or visualization to make data immediately clear.
3. **Measure regularly**: establish a regular measurement rhythm (daily, weekly, per iteration) — not occasional spot-checks.
4. **Use funnel decomposition**: for multi-step processes, draw the funnel and find the biggest dropout stage.
5. **Experiment and iterate**: propose hypotheses based on data, design controlled experiments (see X02), observe results, repeat.

## 4. Traps and Counter-Examples

### Trap 1: Optimizing the Wrong Metric

Choosing a metric that's easy to measure but irrelevant to the real goal leads to "data-driven wrong decisions." Like optimizing page load time while ignoring user retention, or optimizing annotation speed while ignoring accuracy. Data itself is neutral, but metric selection reflects your values. Ensure your metrics correlate with the ultimate goal, even if they're not the ultimate goal itself.

### Trap 2: Over-Relying on Short-Term Metrics

Low-latency metrics are useful, but ignoring long-term metrics entirely can lead to local optima. For example, improving daily active users might involve decisions that harm long-term retention. Track metrics at multiple timescales, not just the fastest-feedback one.

### Trap 3: False Precision with Insufficient Data

When sample size is too small or measurement methods are biased, data creates false impressions of precision — drawing conclusions from 10 samples, or using biased sampling methods. In these cases, acknowledging uncertainty is more honest than pretending to have data support.

### Trap 4: Ignoring Data Collection Costs

Sometimes getting perfect data costs too much. For full-coverage annotation checking, you might need to build a complex tool. In these cases, weigh data quality against collection cost, rather than blindly pursuing perfection.

## 5. Relationship to Other Axioms

- **M03 (Quantified Prioritization)**: data is the foundation of quantification. Without data, priority ordering becomes gut feel.
- **X02 (Systematic Debugging)**: debugging is experiment design, and experiments produce data. Data drives every step of debugging.
- **V02 (Verifiability)**: data is the core of verifiability. Can't measure = can't verify = can't trust.
- **T02 (Results Certainty)**: data is the source of certainty. Opinions may be vague, but data is clear.
- **T03 (Context Isolation)**: measuring data in isolated contexts eliminates interference, improving signal quality.

---

**Final thought**: data doesn't lie, but data can be misread. The key is choosing the right metrics, measuring with the right methods, and observing at the right timescale. When you do these things, data becomes your most reliable advisor — untwisted by emotion, bias, or power dynamics.

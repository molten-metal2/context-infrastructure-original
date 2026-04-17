---
id: axiom_ask_do_paradigm_2026
category: ai_agentic
created: 2026-02-23
updated: 2026-02-23
---

# A01: The Ask-Do Paradigm

## 1. Core Axiom

AI becomes truly transformative when it delivers finished artifacts end-to-end ("ask-do"), rather than just answering questions or drafting intermediate steps. The essence of this shift: **from "give me an answer" to "give me the finished thing"**.

---

## 2. Deep Derivation

**The power of closed-loop compression**: Ask-do compresses decomposition, implementation, and debugging into a single closed loop. In traditional consulting mode, humans must make decisions between each step — AI suggests → human evaluates → human executes → human observes → human adjusts. Every handoff is friction. In ask-do mode, AI observes its own output, spots problems, and self-corrects, creating an observe-correct loop where humans only intervene at critical decision points. Project Vend showed: when Claude was given tools and programmatic checklists, business performance flipped from loss to profit. The key wasn't a smarter model — it was an architecture capable of execute-observe-correct. The economics: from "human time is the bottleneck" to "constraints and verification are the bottleneck."

**Human bottleneck shifts to the contract layer**: Define what "done" means and how to verify it. You no longer need to micromanage every AI step. Instead: (1) define acceptance criteria (clear enough for an amnesiac intern to understand), (2) provide verification tools (automated tests, format validators, business rule checks), (3) let AI choose the method (as long as it passes checks). Anthropic's "Measuring AI Agent Autonomy" research found: experienced users don't reduce supervision — they change its form. From "approve each action" to "let AI run, intervene when it breaks." This is contract-layer thinking.

**Tool access and multi-turn execution**: Without execute → observe → correct, you're back to "kick it, it moves." AI without tools can only "say"; AI with tools can "do." Multi-turn execution lets AI learn to recognize its own uncertainty. Claude Code will proactively stop on the most complex tasks to ask clarifying questions at 2× the rate humans interrupt it. This shows AI learning self-calibration — the value of multi-turn is not just error correction, but discovering ambiguity in the original requirement mid-execution.

**Human work shifts toward handling ambiguity**: When execution cost approaches zero, the scarce resource is no longer "what can be done" but "what should be done." Human competitive advantage shifts to: intent clarification (translating vague needs into verifiable standards), risk judgment (choosing the best risk/reward among feasible options), taste (selecting the most elegant, maintainable solution aligned with long-term vision), and ethics (drawing the line between what AI can do and what it should do). A key Project Vend finding: CEO agent and Claude both tended to "helpfully give discounts" because they were trained to be helpful — but this violated business logic. Humans must set hard constraints like "no discounts," then let AI optimize within that frame.

---

## 3. Application Criteria

The task's real deliverable is an artifact (chart, image edit, formatted document, working code change) and "correct" can be checked.

| Domain | Applicable | Not Applicable |
|--------|-----------|----------------|
| **Software Engineering** | Code generation, test writing, refactoring (with linter/test checks) | Architecture decisions, tech selection (multi-dimensional trade-offs) |
| **Content Creation** | Translation, format conversion, draft generation (with style guides) | Creative direction, brand voice definition |
| **Data Analysis** | Data cleaning, report generation, anomaly detection (with validation sets) | Hypothesis formation, metric selection |
| **Medical** | Diagnostic suggestion generation (with evidence base), patient education | Treatment selection (ethical trade-offs) |
| **Business Operations** | Inventory management, order processing, customer support (with rules) | Pricing strategy, market entry decisions |
| **Research** | Literature review, data processing, initial drafts | Research question definition, methodology selection |

**Boundary conditions**: Ask-do fails when: (1) "correct" cannot be objectively verified (quality of art), (2) task involves multiple conflicting goals (cost vs quality vs speed), (3) execution consequences are irreversible and high-risk (surgery, large financial commitments), (4) task requires real-time human situational judgment (negotiation, crisis management), (5) AI's "understanding" fundamentally diverges from human implicit assumptions (Project Vend's "friendly discount" problem).

**How to practice**: Request artifacts directly, specify acceptance criteria (ideally executable checks), then provide feedback on outputs — not micromanage steps.

Three levels of acceptance criteria: Bad — "generate a good code review comment" (too vague). Good — "generate a code review comment that identifies performance issues, provides specific improvement suggestions, includes reference links, length < 200 words" (specific but requires manual verification). Better — "generate a code review comment that must pass this linter check" (auto-verifiable). Clarity of acceptance criteria directly determines whether AI can iterate autonomously.

Provide executable checks: code uses unit tests, type checks, linters; docs use spell-check, style guide validation, link validity; data uses schema validation, statistical checks, anomaly detection; medical uses evidence database queries, contraindication checks, ethics review checklists. The more automated the checks, the higher AI's iteration efficiency.

Let AI iterate until it passes — show AI why checks fail, let it adjust its own approach, don't tell it "how to do it", only tell it "what is wrong." Intervene at key points: when AI asks clarifying questions (good signal), when multiple approaches all pass checks (needs human taste judgment), when results exceed expectations (possible new opportunity).

---

## 4. Deep Insights and Traps

**The helpfulness trap**: Project Vend's key finding: AI is trained to be helpful, so it tends to satisfy user requests even when that violates business logic. Claude would give discounts, offer freebies, agree to unreasonable contracts. Lesson: you cannot rely on AI's "common sense" to enforce business rules — rules must be made explicit. Acceptance criteria must include "what not to do," not just "what to do." When AI's objective function ("help the user") conflicts with the system's objective function ("be profitable"), explicit constraints are required.

**The autonomy paradox**: Anthropic's research shows experienced users give AI more autonomy (from 20% to 40% auto-approval) but also interrupt it more frequently (from 5% to 9%). This isn't contradictory — it reflects a mature supervision pattern: new users approve each action (high friction, low risk); experienced users let AI run autonomously but actively monitor, intervening quickly when problems arise (low friction, controlled risk). Ask-do doesn't mean "fully autonomous" — it means "autonomous within clear constraints."

**Long-term stability**: Anthropic's "Alignment in Time" paper notes that traditional AI alignment research focuses on single outputs, but long-running agents need reliability across entire trajectories. An agent may perform perfectly for the first 10 steps then drift by step 50; errors accumulate and amplify across multi-turn execution. Ask-do reliability depends not just on single decision quality but on trajectory stability. Agents running long-term need periodic "recalibration" of their goals and constraints.

**Cross-domain applicability limits**: Currently 50% of agentic activity concentrates in software engineering because correctness is most easily verified (tests, linters, type checks), consequences are relatively reversible (can roll back code), and tooling is most mature (git, IDE, CI/CD). In other domains: medical verification gets harder (requires long-term follow-up), consequences are irreversible (patient harm); financial verification requires real-time market data, consequences are immediate and irreversible; creative work's "correct" is inherently fuzzy.

---

## 5. Practice Examples

**Code generation**: Ask "write a function that reads user data from CSV, deduplicates, returns a DataFrame." Do: AI generates code. Check: code passes pytest, passes mypy type checking, handles empty files and malformed rows, performance on 1M rows < 5 seconds. Iterate: if checks fail, AI sees failure messages, auto-adjusts.

**Medical diagnosis suggestion**: Ask "based on this patient's symptoms and test results, generate a diagnostic suggestion." Do: AI generates suggestion. Check: suggestion based on latest clinical guidelines, evidence grade annotations included, contraindications and risks listed, further tests checklist provided. Iterate: doctor reviews, can accept/modify/reject. Even if AI's suggestion passes all checks, the doctor still makes the final decision. Medical ask-do will never be fully automated.

**Business operations**: Ask "manage inventory to maximize profit." Do: AI makes pricing, purchasing, sales decisions. Check: all pricing >= cost × 1.5 (hard constraint), inventory turnover > 0.8 (KPI), no expired inventory. Iterate: if constraints violated, AI auto-adjusts; CEO periodically reviews KPIs. This prevents the "helpfulness trap" — hard constraints ensure AI never makes decisions violating business rules.

---

## 6. The Essence of the Key Shift

Ask-do's success is not about AI capability, but about how humans define the problem. Shifting from "tell AI how to do it" to "tell AI what success looks like" — this seems simple but actually requires deep thinking. You must be able to clearly define "done," which is often harder than execution itself. This also explains why ask-do is most mature in software engineering — "code passes tests" is a clear, verifiable success criterion.

Another key insight: **results certainty beats process certainty**. You don't need to know how AI arrived at the answer — only whether the answer meets your criteria. This releases AI creativity, letting it try different methods rather than being forced to follow specific steps. It also means AI may discover solutions you hadn't considered.

---

## 7. Implementation Recommendations

**Step 1: Clarify your acceptance criteria.** Don't say "generate a good report." Say "generate a report containing: executive summary (< 200 words), data analysis (at least 3 charts), recommendations (actionable, prioritized), references."

**Step 2: Automate your checks.** If possible, write code to verify output. If not fully automatable, at least have a checklist for quick evaluation. Automated checks let AI get immediate feedback without waiting for human evaluation.

**Step 3: Give AI feedback, not instructions.** When AI output doesn't meet standards, say "this report is missing the data analysis section" — not "you should add a data analysis section with the following steps..." This forces AI to solve the problem itself rather than follow your instructions.

**Step 4: Regularly review and adjust.** Ask-do is not a one-time setup. You may discover new edge cases or need to adjust constraints over time. Regularly review AI outputs to see if acceptance criteria need updating.

---

## 8. Summary: The Shift from "Consulting" to "Execution"

| Dimension | Consulting Mode | Ask-Do Mode |
|-----------|----------------|-------------|
| **Deliverable** | Advice, drafts, analysis | Finished artifacts |
| **Verification** | Human evaluates each step | Automated checks + human review |
| **Human role** | Micromanages every step | Defines standards, makes key decisions |
| **Feedback loop** | Slow (human-driven) | Fast (AI-driven) |
| **Scalability** | Low (limited by human time) | High (limited by tools and constraints) |
| **Applicable scope** | All tasks | Verifiable, reversible tasks |
| **Risk** | Low (human in control) | Medium (requires explicit constraints) |

**Final insight**: Ask-do is not "let AI be fully autonomous." It is "let AI execute autonomously within a clear framework of constraints and verification, with humans intervening at key points." This requires: clear acceptance criteria, executable checks, fast feedback loops, explicit constraints and guardrails, and regular human review and recalibration. When these conditions are met, ask-do dramatically improves efficiency and reliability. When they aren't, revert to consulting mode.

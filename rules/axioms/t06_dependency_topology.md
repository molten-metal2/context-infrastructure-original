---
id: axiom_dependency_topology_2026
category: tech_decisions
created: 2026-02-23
updated: 2026-02-23
---

# T06: Dependency Topology Over Task Count

## 1. Core Axiom

Architectural decisions should be based on dependency graphs — parallelism, critical path, coupling — not on simple task count or gut feel about "which is more important." Task lists are flat; reality is a network.

## 2. Deep Derivation

### 2.1 The Limitation of Flat Task Lists

The instinct "more tasks = more work = need more resources" is almost always wrong. What determines project duration isn't total task count but the longest path through the dependency graph — the critical path. Two projects can both have 100 tasks, but if Project A has 80 tasks in parallel and only a 20-task critical path, while Project B has 50 tasks in serial, their complexity is completely different.

Similarly, intuition about "this task seems important so we should do it first" is unreliable. "Importance" is a subjective feeling; critical path is an objective measurement. A task that feels unimportant might sit on the critical path and block all subsequent work. A task that feels important might be completely parallelizable with other work.

### 2.2 Coupling Determines Maintainability

In software architecture, dependency relationships also determine maintainability. Low-coupling components are easy to test, replace, and parallelize. High-coupling components might only be one piece, but touching it breaks everything else — the real architectural burden.

When evaluating migration costs, modular components (even if numerous) are usually easier to handle than a single monolithic but highly coupled system. Because coupling topology determines refactoring complexity, not function count. A 100-function module that everyone depends on is far harder to refactor than 100 independent small functions.

### 2.3 Time Cost vs. Coordination Cost

For multi-agent or multi-team collaboration, dependency topology directly determines communication overhead and coordination cost. When two tasks are independent (no data dependencies), they can be safely parallelized — the team's total throughput grows. But when tasks have dependencies, parallelizing them requires additional synchronization mechanisms, which might cost more than the time saved.

The right question is: "Which tasks can safely run in parallel?" not "Which tasks seem most parallelizable?" Safety is determined by dependency relationships, not feelings.

### 2.4 Find Critical Paths First

In project management, identifying the critical path is the first task before starting any work. Because:
1. Critical path tasks have no slack — any delay directly delays the overall project
2. Non-critical path tasks can delay appropriately to free up resources for critical path
3. Acceleration efforts should focus on critical path tasks

In AI project design, the same principle applies. Before starting a multi-agent pipeline, map the dependency graph, identify the critical path, then optimize the critical path first. Other tasks are only worth optimizing after the critical path is no longer the bottleneck.

### 2.5 Data Dependency vs. Task Dependency

A common mistake is conflating data dependency and task dependency. Data dependency means "Task B needs data produced by Task A"; task dependency means "Task B should start after Task A is complete" (even if there's no direct data dependency).

Often, we impose more task dependencies than actually exist based on intuition or habits, severely limiting parallelism. When organizing work, explicitly ask: "Is this a real data dependency, or just a habit/feeling?" Eliminating unnecessary task dependencies can dramatically improve execution efficiency.

## 3. Application Criteria

### When to Use

- **Multi-agent pipeline design**: identify true task dependencies before assigning work, maximize parallelism
- **Project scheduling**: find the critical path before starting any work, focus resources on critical path tasks
- **Code refactoring**: assess by coupling graph, not file count or function count
- **Feature prioritization**: in addition to business value, consider dependency relationship impact
- **Migration decisions**: evaluate migration complexity based on coupling topology, not code volume

### How to Practice

1. **Draw the dependency graph**: use a simple DAG (directed acyclic graph) to explicitly represent task dependencies. Don't just enumerate tasks.

2. **Identify the critical path**: find the longest path in the graph. All optimization efforts should focus here first.

3. **Distinguish necessary from unnecessary dependencies**: explicitly ask "is this a real data dependency?" Eliminate unnecessary dependencies to increase parallelism.

4. **Evaluate coupling**: for each task/module, consider "if this changes, how much else is affected?" High coupling = high risk = prioritize design.

5. **Dynamic adjustment**: as the project progresses, dependencies may change. Regularly revisit the dependency graph to ensure it reflects current reality.

## 4. Common Traps

### 4.1 Invisible Dependencies

Dependencies can be hidden at many levels: data layer (DB schema), service layer (API contracts), infrastructure layer (deployment dependencies), even human layer (who reviews whose code). Only dependencies you see can be managed. Build a habit of surfacing implicit dependencies.

### 4.2 Circular Dependencies

Circular dependencies (A depends on B, B depends on A) are architectural hazards. They make any change extremely difficult to test and deploy. When you discover a circular dependency, it usually means the design needs to change, not that you need better tooling to handle it.

### 4.3 Confusing Logical Order with Mandatory Dependencies

"This feels like it should be done first" ≠ "This must be done first." Often there are logical orderings that actually have no data dependency. Conflating these two greatly reduces parallelism.

### 4.4 Over-Optimizing Non-Critical Path

Parallelism feels good, so we often end up optimizing non-critical path tasks (because they're "easier" or "more interesting"), neglecting the critical path. This is a common prioritization mistake. Measure first, then optimize.

## 5. Relationship to Other Axioms

- **M03 Quantified Prioritization**: dependency topology is the basis for quantifying priorities. Priorities must consider critical path position.
- **T07 Isolate-Process-Verify Loop**: isolate design should consider task dependency relationships, avoiding unnecessary coupling.
- **X03 Efficiency Determined by Bottlenecks**: the critical path is the efficiency bottleneck. This axiom and T06 are deeply complementary.
- **T03 Context Isolation**: when designing multi-agent context isolation, use dependency graph to determine isolation boundaries, not org chart.

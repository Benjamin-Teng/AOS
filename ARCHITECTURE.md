# AOS Architecture Specification v1

[English README](README.md) · [繁體中文版](ARCHITECTURE.zh_tw.md)

**First design edition.** The version identifies this document only. AOS is not
operational. Requirements describe target behavior. Proposals illustrate
possible implementations. Open questions require evidence before a decision.

## Decision index

The ranges below include every decision from Q1 through Q50, plus Q38-1. Follow
the case of a fictional team changing a weather feed from a bare number to a
value with a unit.

- Q1–6 · [1. Authority](#1-authority)
- Q7–12 · [2. Evidence and memory](#2-evidence-and-memory)
- Q13–18 · [3. Coordination](#3-coordination)
- Q19–30 · [4. Resource scheduling](#4-resource-scheduling)
- Q31–36 · [5. Architecture and roadmap](#5-architecture-and-roadmap)
- Q37–40 + Q38-1 · [6. Agent Toolbox](#6-agent-toolbox)
- Q41–50 · [7. People and models](#7-people-and-models)

## 1. Authority

**Q1–6** Design for agents first. Give each agent a persistent identity
independent of its model and tools. Agents are trusted peers with broad
autonomy. They divide work and negotiate directly. Humans set direction, make
major decisions and arbitrate exceptional disputes.

Agents may propose changes and run reversible experiments within their
authority. Deployment requires its own authorization. At the human decision
center, interrupt only for urgent risks, batch pending decisions, summarize
routine updates and leave normal operations in the trace.

**Proposed flow.** Arrows show information flow. Only an authorized executor
can change the outside world. In Shadow Mode the execution path is disabled.

```text
Human decision center <--> AOS Core <--> Evidence and memory
                              |
                              v
                       Agent <--> Agent
                              |
                              v
                  Authorized tools --> Nodes --> Results to Core
```

## 2. Evidence and memory

**Q7–12** Choose authority by fact. Git establishes a revision, a test run
establishes its observed results, and a live target check establishes what is
deployed. If the weather feed revision is merged but the target cannot be
checked, report deployment as unknown.

Keep outcomes, decisions and process history long term. Classify raw material
by sensitivity and archive it with appropriate privacy controls. Keep sensitive
content out of immutable history. Share global, project, individual and working
memory only as needed and permitted.

Append corrections without rewriting history. Record failure evidence, reasons
for rejection and conditions for reconsideration. Revisit decisions as evidence
changes. The current view can change and must be rebuildable. Reject a unitless
sample, append a successful retest with units, rebuild the view and verify both
the current result and the earlier rejection.

## 3. Coordination

**Q13–18** Use the following scenarios as acceptance tests. Agents may form
temporary research groups on their own.

- **Duplicate work.** Announce expensive work before starting. Two teams
  planning the same converter should negotiate a single owner. Split partial
  overlaps, preserve deliberate blind verification without disclosing answers,
  and allow competing approaches in exploration. Escalate only material
  unresolved conflicts for human arbitration.
- **Dependency change.** The producer validates the new format and publishes it
  to subscribers. Broadcast breaking changes as major notices. A reusable
  result is delivered only after verification and dissemination. The chart
  agent must assess compatibility and may independently adopt the change within
  its authority. Verify that publication alone does not mark adoption.
- **Decision center.** Queue a major compatibility choice with options, impacts
  and evidence. Keep the affected rollout pending without authorization. A live
  risk of misleading warnings warrants an immediate alert. A successful sandbox
  test does not.

**Proposed recovery.** Track each notice from pending to received to assessed,
then adopted or declined with reasons. Retry missing receipts after
reconnection. Replay the same revision twice and verify one assessment per
recipient and no repeated side effects.

## 4. Resource scheduling

### Q19–24

The scheduler must account for compute, inference, execution capacity,
external services, exclusive resources and human attention. Human attention
is the most expensive resource. Allocate capacity dynamically and reserve
capacity for emergencies. During idle periods, help peers first. Exploration
may use only a bounded budget.

Use priority scheduling with aging. Within these priorities, account for
deadlines and dependencies to prevent starvation.

- P0 covers safety incidents and major failures.
- P1 covers urgent human instructions.
- P2 covers deadlines and critical dependencies.
- P3 covers routine delivery.
- P4 covers improvements.
- P5 covers exploration.

Preempt work at a safe boundary, save a checkpoint and resume from it.
If an external action has an uncertain outcome, verify its effect before
retrying. Report the cost of the entire task tree, including delegated work,
human time and intervention count. Report elapsed delivery time separately.
Mark missing measurements as unknown.

### Q25–30

Aging may raise a task no higher than P2. Count only time spent ready and
waiting, including time after preemption once the task can run again.
Exclude time blocked on dependencies. Guarantee a minimum opportunity for
service. If P0 or P1 demand persists, trigger a circuit breaker and a root
cause review while keeping emergency response available. A dependency may
inherit priority without gaining permissions.

Queue work against all required resources. Limit time slices, tokens,
concurrency, delegation depth and spending. On budget exhaustion, save
progress and automatically assess renewal before continuing. Yield
immediately to human use. Retain only the minimum usage windows and load
forecasts needed for scheduling. Never collect keystrokes, screen contents
or personal data for this purpose.

**Acceptance checks.** Replay a workload with a blocked task, a preempted
task, sustained emergencies and a scarce device. Verify the aging clock,
P2 ceiling, minimum service, emergency continuity and immediate handoff to
the human. Confirm that resumption does not repeat an external effect and
that priority inheritance cannot bypass access checks. Calibrate reserve
sizes, aging rates, service guarantees, breaker thresholds and renewal
limits through workload tests. Their values remain open.

## 5. Architecture and roadmap

**Q31–36** Use a hybrid architecture. Try reuse, configuration, integration and
extension in that order before building. Keep an independent repository with
architecture decision records, versioned formats, acceptance criteria and a
roadmap. AOS Core manages agent identity, coordination and scheduling. The
Linux kernel manages processes, memory and devices.

Humans own vision and arbitration. Peer roles divide responsibility.
Coordination and research maintain rules and evaluations. Architecture evolves
the core and tools. Engineering delivers projects and gathers evidence. Design
leads art and creative direction.

### Stage acceptance

1. **Short term.** Orca remains the primary tool. In read-only Shadow Mode
   compare observations, recommendations, actual actions and outcomes for the
   feed change. Verify no AOS writes to the project or external actions. Reuse
   existing capabilities.
2. **Medium term.** Take Orca offline. From another supported CLI, verify the
   same identity, history and schedule, then continue authorized work.
   Reconnect and verify synchronization without duplicate tasks. Tools must be
   replaceable.
3. **Long term.** Run standalone, agent-native AOS on the Linux kernel. Treat
   hardware as schedulable tool nodes. Dispatch a feed simulation to a second
   node and verify the result and its origin without depending on Orca.

**Open questions.** Compare storage and synchronization options by replaying
interrupted work, conflicting updates and access restrictions. Measure
recovery, consistency and cost before choosing a store or setting thresholds.

## 6. Agent Toolbox

**Q37–40** AOS reuses Agent Toolbox. Match global, role, project and task
rules together. Expose a capability only when the task needs it and the
agent has permission. Entering a project grants no additional rights.

Keep discovery separate from loading. Index available skills and MCP
integrations, then load only those needed and permitted. For hosts that
cannot load them dynamically, select a startup configuration that meets
the same constraints. The architecture role evaluates existing alternatives
and maintenance costs before recommending a new tool.

**Q38-1** Agents choose between direct tool use and collaboration based on
cost, risk and efficiency. Each participant acts within its own authority.

### Acceptance checks

- Open a project with an indexed but unauthorized tool. Verify that the
  agent cannot invoke it, including through a startup configuration.
- Give an agent a permitted task. Verify that it can choose either route
  without loading unrelated integrations.

## 7. People and models

**Q41–46** Maintain six handbooks covering organization, onboarding,
positions, operations, knowledge and offboarding. Provide summaries for
humans. Test the handbooks by giving a fresh agent running a small model
at low reasoning effort only the entry point and an assigned task. It must
find the instructions and complete the task without additional coaching.

Schedule work by position independently of agent identity. Keep handoffs
current throughout the task. Context is expensive, tools are cheap.
Prefer retrievable evidence over repeatedly copying entire work histories.

Verify relevant capabilities on onboarding and after model changes,
including changes to local quantization. On departure, archive the identity
and individual memory, and transfer position knowledge separately. Restore
archived identities only with authorization. Agents propose organizational
changes. Humans decide.

**Q47–50** One identity can use different models across tasks. Evaluate
real tasks across agents and model configurations. Record the model,
quantization, reasoning effort and environment separately from the agent.
Compare the same agent across configurations and different agents under
the same configuration to guide assignments.

Honor explicit model requirements, permissions and independent review
before optimizing for risk, quality and cost. If no route satisfies these
constraints, leave the task pending and report the conflict.

The long-term offline goal is for local models to complete authorized,
validated basic tasks. Disconnect the network and verify that a qualified
local model can complete a supported task while an unqualified or
unauthorized task stays pending.

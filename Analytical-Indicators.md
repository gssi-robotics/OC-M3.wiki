# Analytical Indicators

This page maps Section 6.3 of the paper to the diagnostic methods in `CollaborationPatternCypher` and to the evaluation export.

## Indicator mapping

| Paper indicator | Implementation method or output | Denominator / unit |
| --- | --- | --- |
| Structure occurrence count | Number of rows from the corresponding occurrence query | Occurrences |
| Time-normalized occurrence rate | Compute `count / obsTime` from occurrence counts and entity durations | Occurrences per second |
| Handover transition | `transitionTime` from `robot_handover()` | Seconds |
| Switch transition | `switchTime` from `objective_switch()` | Seconds |
| Capability-return interval | `returnTime` from `capability_driven_return()` | Seconds |
| Parallel overlap | `overlapDuration` from parallel queries | Seconds |
| Control-event context | Control lists returned by handover/switch queries | Concrete Control events |
| Retention ratio | `allocation_continuity(objective_type)` | Retained objective `DF` / all objective `DF` |
| Team size and workload share | `resource_participation(objective_type)` | Task count and robot-seconds |
| Requirement count and availability | `capability_demand_availability(objective_type)` | Task requirements / capable robots |
| Shared robots/capabilities/providers | Parallel occurrence queries | Concrete node sets |
| Synchronization delay and branch wait | `synchronization_diagnostics_parallel_segments()` | Seconds |
| Objective throughput and effort | `objective_performance(objective_type)` | Seconds and ratio |

## Occurrence count and rate

For entity `t` and collaboration structure `cs`:

```text
count_cs(t) = number of distinct occurrences involving t
rate_cs(t)  = count_cs(t) / obsTime(t)
```

Observation time is:

- Mission/Segment: first correlated Task start to last correlated Task end.
- Robot: first correlated Task start to last correlated Task end.

The query library also exposes `handoverIntensity` and `switchIntensity`. These divide occurrences by Task transition opportunities and are **not equivalent** to the paper's time-normalized rate. Keep the fields separate in statistical analysis.

## Temporal values

```text
handoverTime(x)  = e_j.start - e_i.end
switchTime(x)    = e_j.start - e_i.end
capReturnTime(x) = e_k.start - e_i.end
parallelTime(x)  = overlap(o_1,o_2)
```

The average for an entity is the arithmetic mean over its associated occurrence values. Do not pool values across perspectives without retaining the perspective column.

## Operational Control context

For non-overlapping Task events, the paper defines the transition interval `[e_i.end,e_j.start]`. Handover and switch queries return Control events of the involved robot whose intervals intersect it:

```text
control.start <= e_j.start AND e_i.end <= control.end
```

The implementation also returns Task-preparation Control lists. The evaluation export keeps preparation fields separately; use the transition-context fields for a strict implementation of the paper's interval definition.

## Allocation continuity

```text
retentionRatio(o) = same-robot objective DF transitions / all objective DF transitions
```

Method: `allocation_continuity('Mission')` or `allocation_continuity('Segment')`.

## Resource participation

```text
share(robot,o) = sum duration of Tasks executed by robot for o
                 / sum duration of all Tasks for o
```

`resource_participation()` returns both count-based `taskShare` and duration-based `effortShare`. The paper workload formula corresponds to `effortShare`.

## Capability demand and availability

```text
reqCount(c,o) = number of Task executions in o requiring c
availability(c) = number of Robots providing c
demandAvailability(c,o) = reqCount(c,o) / availability(c)
```

The implementation field is named `demandPerProvider`. Its formula corresponds to `demandAvailability` in the paper.

## Parallel resource coupling

Parallel queries return:

- `sharedRobots = team(o_1) ∩ team(o_2)`
- `sharedRequiredCapabilities = req(o_1) ∩ req(o_2)`
- `sharedCapabilityProviders = providers(c) ∩ team(o_1) ∩ team(o_2)`

## Synchronization diagnostics

The implementation currently diagnoses pairs of overlapping Segments and returns `syncDelay`, `branchWait1`, `branchWait2`, and `totalBranchWait`. When reproducing a paper interpretation based on a set containing more than two simultaneous branches, record that the current query operates pairwise.

## Evaluation package

| File | Relevant content |
| --- | --- |
| `occurrence_counts.csv` | Counts by strategy, structure, and perspective |
| `occurrences.csv` | Concrete event/entity identifiers and temporal/context evidence |
| `indicators_long.csv` | One numeric diagnostic value per observation |
| `strategy_summary.csv` | Strategy/perspective summary |
| `collaboration_variants.csv` | Mission-level collaboration signatures |
| `robot_handover_network.csv` | Directed handover network |
| `entity_duration_summary.csv` | Mission, Robot, and Segment observation durations |
| `activity_duration_summary.csv` | Task and Control activity durations |
| `activity_transition_summary.csv` | `DF` and `DF_Control` transition summaries |


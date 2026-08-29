# Capability-Driven Return

## Paper definition

A capability-driven return follows an objective-perspective Task chain `e_i ->_o e_j ->_o e_k`. The same robot `ro_a` executes `e_i` and `e_k`; a different robot `ro_b` executes the intermediate event `e_j`. The paper requires the intermediate robot to provide all capabilities required by `e_j`, while at least one of those capabilities is unavailable to `ro_a`.

Occurrence tuple:

```text
<e_i, e_j, e_k, o, ro_a, ro_b, C>
```

where:

```text
C = {c | e_j-[:REQ]->c, ro_b-[:HAS]->c, and ro_a does not provide c}
```

## Authoritative query

| Item | Value |
| --- | --- |
| Python method | `CollaborationPatternCypher.capability_driven_return(objective_type)` |
| Mission key | `capability_driven_return_mission` |
| Segment key | `capability_driven_return_segment` |
| Source | `query-lib/collab_patterns.py`, method `capability_driven_return` |

## Definition-to-Cypher mapping

| Paper condition | Cypher implementation |
| --- | --- |
| `e_i ->_o e_j ->_o e_k` | `(e_i)-[df_ij:DF]->(e_j)-[df_jk:DF]->(e_k)` with both edges bound to `o` by `type` and `perspective_id` |
| Same objective | All three events connect to the same `o` through `CORR` |
| Return structure `A-B-A` | `e_i` and `e_k` correlate to `ro_a`; `e_j` correlates to `ro_b`; `ro_a <> ro_b` |
| Intermediate requirement | `(e_j)-[:REQ]->(c)` |
| Intermediate robot provides all Task requirements | Guaranteed by the feasible-allocation/import invariant; the occurrence query directly matches `(ro_b)-[:HAS]->(c)` for each explaining capability only |
| Returning robot lacks capability | `NOT (ro_a)-[:HAS]->(c)` |
| Non-empty capability evidence | `collect(DISTINCT c)` followed by `size(...) > 0` |
| Task-only semantics | `e_i.Type`, `e_j.Type`, and `e_k.Type` are all `Task` |

## Feasibility assumption

There is one deliberate paper-to-query assumption. The formal definition includes `requirements(e_j) subset capabilities(ro_b)`. The Cypher occurrence query does not independently reject an event when `ro_b` lacks a different required capability; it relies on the generator and imported execution log to guarantee that a robot executes only feasible tasks. It directly verifies only the non-empty explaining set `C`.

Validate that assumption before reproducing the counts:

```cypher
MATCH (event:Event {Type:'Task'})-[:CORR]->(robot:Entity {type:'Robot'})
MATCH (event)-[:REQ]->(required:Capability)
WHERE NOT (robot)-[:HAS]->(required)
RETURN event.event_id AS event,
       robot.id AS robot,
       required.name AS missingCapability
ORDER BY event, missingCapability;
```

The expected result is zero rows. Non-zero rows mean that the implementation result is not equivalent to the complete paper condition until the input or query is corrected.

## Mission Segment-consistency guard

For `objective_type='Mission'`, the generated query adds this rule:

- If all three events have Segment correlations, a single Segment must be shared by `e_i`, `e_j`, and `e_k`.
- If Segment correlations are not available for all three events, the Mission occurrence is evaluated without the shared-Segment requirement.

This implements the paper requirement that a mission-level capability-driven return must not span different Segment instances when Segment evidence is available.

## Returned evidence

The query returns the three events, objective, returning robot, intermediate robot, capability set, preparation Control events for each Task, `transitionToIntermediate`, `transitionBack`, `intermediateDuration`, `intermediateActivity`, and `returnTime`.

The paper temporal value is:

```text
returnTime = e_k.start - e_i.end
```

## Diagnostic query

`cap_return_diagnostics_by_capability(objective_type)` unwinds `C` and returns, for each capability, `capReturnCount`, global `providerCount`, and `avgReturnTime`.

Capability demand relative to availability is computed separately by `capability_demand_availability(objective_type)`.

## Validation query

```cypher
MATCH (e_i:Event {event_id:$event_i})-[df_ij:DF]->
      (e_j:Event {event_id:$event_j})-[df_jk:DF]->
      (e_k:Event {event_id:$event_k})
MATCH (e_i)-[:CORR]->(ro_a:Entity {type:'Robot'})<-[:CORR]-(e_k)
MATCH (e_j)-[:CORR]->(ro_b:Entity {type:'Robot'})
MATCH (e_j)-[:REQ]->(capability:Capability)<-[:HAS]-(ro_b)
WHERE ro_a <> ro_b
  AND NOT (ro_a)-[:HAS]->(capability)
RETURN e_i, e_j, e_k, df_ij, df_jk, ro_a, ro_b,
       collect(DISTINCT capability) AS explainingCapabilities;
```

If expected occurrences are missing, verify `REQ`/`HAS` first, then verify the Mission shared-Segment guard. A robot sequence `A-B-A` alone is not sufficient.

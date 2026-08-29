# Robot Handover

## Paper definition

A robot handover is observed from a selected objective perspective `o` (`Mission` or `Segment`). Two Task events are consecutive for `o`, their executing robots differ, the source robot does not continue on the objective in parallel with the target event, and the target robot was not already participating in parallel with the source event.

Occurrence tuple:

```text
<e_i, e_j, o, ro_i, ro_j>
```

## Authoritative query

| Item | Value |
| --- | --- |
| Python method | `CollaborationPatternCypher.robot_handover(objective_type)` |
| Mission key | `handover_mission` |
| Segment key | `handover_segment` |
| Source | `query-lib/collab_patterns.py`, method `robot_handover` |

Print the exact variants with `factory.robot_handover('Mission')` and `factory.robot_handover('Segment')`.

## Definition-to-Cypher mapping

| Paper condition | Cypher implementation |
| --- | --- |
| `e_i ->_o e_j` | `MATCH (e_i)-[df:DF]->(e_j)` plus `df.type = objective_type` and `df.perspective_id = o.id` |
| Both events belong to `o` | `(e_i)-[:CORR]->(o)<-[:CORR]-(e_j)` |
| Executing robots | `(e_i)-[:CORR]->(ro_i)` and `(e_j)-[:CORR]->(ro_j)` with `type='Robot'` |
| Different robots | `ro_i <> ro_j` |
| Task-only semantics | `e_i.Type = 'Task' AND e_j.Type = 'Task'` |
| Source does not continue concurrently | First `NOT EXISTS` block follows robot-perspective `DF` from `e_i` and rejects an overlapping same-objective `e_k` |
| Target was not already participating concurrently | Second `NOT EXISTS` block follows robot-perspective `DF` into `e_j` and rejects an overlapping same-objective `e_l` |

The overlap test is strict:

```cypher
candidate.start < other.end AND other.start < candidate.end
```

Touching intervals are therefore non-overlapping.

## Returned evidence

The query returns `e_i`, `e_j`, `objective`, `fromRobot`, `toRobot`, `transitionTime`, source/target activities, Task-preparation Control events, Control events intersecting the transition interval, target capabilities, source-missing target capabilities, and the derived `capabilityDriven` flag.

The `capabilityDriven` flag enriches a handover; it does not change the handover occurrence definition.

## Diagnostic queries

| Indicator | Method |
| --- | --- |
| Count, opportunities, intensity, average transition | `handover_diagnostics_by_objective(objective_type)` |
| Directed robot handover network | `robot_handover_network(objective_type)` |
| Complementary retention ratio | `allocation_continuity(objective_type)` |

`handoverIntensity` uses Task `DF` transition opportunities as denominator. It must not be reported as the paper's time-normalized occurrence rate.

## Validation query

After obtaining an occurrence, verify its objective edge and robot assignments:

```cypher
MATCH (e_i:Event {event_id:$event_i})-[df:DF]->(e_j:Event {event_id:$event_j})
MATCH (e_i)-[:CORR]->(o:Entity)<-[:CORR]-(e_j)
MATCH (e_i)-[:CORR]->(fromRobot:Entity {type:'Robot'})
MATCH (e_j)-[:CORR]->(toRobot:Entity {type:'Robot'})
RETURN e_i, df, e_j, o, fromRobot, toRobot;
```

Common false expectations arise from counting every robot change as a handover. The two concurrency exclusions are part of the paper definition and intentionally remove co-participation cases.


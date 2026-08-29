# Objective Switch

## Paper definition

An objective switch is observed from the Robot perspective. Two consecutive Task events executed by the same robot belong to different objective instances of the selected type.

Occurrence tuple:

```text
<e_i, e_j, ro, o_i, o_j>
```

## Authoritative query

| Item | Value |
| --- | --- |
| Python method | `CollaborationPatternCypher.objective_switch(objective_type)` |
| Mission key | `objective_switch_mission` |
| Segment key | `objective_switch_segment` |
| Source | `query-lib/collab_patterns.py`, method `objective_switch` |

## Definition-to-Cypher mapping

| Paper condition | Cypher implementation |
| --- | --- |
| `e_i ->_ro e_j` | `MATCH (e_i)-[df:DF]->(e_j)` plus `df.type='Robot'` and `df.perspective_id=ro.id` |
| Same executing robot | `(e_i)-[:CORR]->(ro)<-[:CORR]-(e_j)` |
| Source objective | `(e_i)-[:CORR]->(o_i)` and `o_i.type = objective_type` |
| Target objective | `(e_j)-[:CORR]->(o_j)` and `o_j.type = objective_type` |
| Objective changes | `o_i <> o_j` |
| Task-only semantics | `e_i.Type = 'Task' AND e_j.Type = 'Task'` |

Mission and Segment variants are separate. Mission entities are never compared directly with Segment entities.

## Returned evidence

The query returns `e_i`, `e_j`, `robot`, `fromObjective`, `toObjective`, `switchTime`, source/target activities, preparatory Control events for both tasks, and Control events intersecting `[e_i.end,e_j.start]`.

## Diagnostic query

`switch_diagnostics_by_robot(objective_type)` groups occurrences by robot and returns `switchCount`, robot Task-transition opportunities, `switchIntensity`, and `avgSwitchTime`.

`switchIntensity` is occurrence count divided by Task transition opportunities. The paper's time-normalized rate instead uses the robot observation span from the first Task start to the last Task end.

## Validation query

```cypher
MATCH (e_i:Event {event_id:$event_i})-[df:DF]->(e_j:Event {event_id:$event_j})
MATCH (e_i)-[:CORR]->(robot:Entity {type:'Robot'})<-[:CORR]-(e_j)
MATCH (e_i)-[:CORR]->(fromObjective:Entity {type:$objective_type})
MATCH (e_j)-[:CORR]->(toObjective:Entity {type:$objective_type})
RETURN e_i, df, e_j, robot, fromObjective, toObjective;
```

A Segment switch requires Segment correlations on both events. A movement between a Segment task and a mission-only task is not instantiated by the current Segment query because no Segment entity exists on one side.


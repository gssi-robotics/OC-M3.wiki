# EKG Data Model

This page maps the paper's multi-robot data model to the Neo4j schema created by [`query-lib/init_ekg.py`](https://github.com/gssi-robotics/OC-M3/blob/753e2f71af176bcfd4d4b84a49948206a7cbd2cc/query-lib/init_ekg.py).

## Nodes

| Paper concept | Neo4j representation | Required properties |
| --- | --- | --- |
| Task execution event | `(:Event {Type: 'Task'})` | `event_id`, `activity`, `start`, `end`, `Log` |
| Robot-control event | `(:Event {Type: 'Control'})` | `event_id`, `activity`, `start`, `end`, `Log` |
| Mission | `(:Entity {type: 'Mission'})` | `id`, `Log` |
| Segment | `(:Entity {type: 'Segment'})` | `id`, `Log` |
| Robot | `(:Entity {type: 'Robot'})` | `id`, `Log`; optional robot attributes include `capabilities` |
| Capability | `(:Capability)` | `name`, `Log` |

The implementation distinguishes Task and Control through `Event.Type`. The paper may use the shorthand `Task:Event` and `Control:Event`; executable query conditions use `e.Type = 'Task'` and `e.Type = 'Control'`.

## Relationships

| Paper relation | Neo4j relationship | Meaning |
| --- | --- | --- |
| Event correlation | `(:Event)-[:CORR]->(:Entity)` | Task-to-Robot/Mission/Segment or Control-to-Robot correlation |
| Segment containment | `(:Entity {type:'Segment'})-[:PART_OF]->(:Entity {type:'Mission'})` | Parent mission of a segment |
| Robot capability | `(:Entity {type:'Robot'})-[:HAS]->(:Capability)` | Capability provided by a robot |
| Task requirement | `(:Event {Type:'Task'})-[:REQ]->(:Capability)` | Capability required by an executed task |
| Task directly-follows | `(:Event)-[:DF]->(:Event)` | Task-only cover relation for one entity perspective |
| Full robot directly-follows | `(:Event)-[:DF_Control]->(:Event)` | Task/Control cover relation for a Robot |

## Perspective-specific directly-follows

Each `DF` relationship stores `type`, `perspective_id`, `transitionTimeSeconds`, and `transitionTime`. For correlated events `e1` and `e2`, `e1` precedes `e2` when `e1.end <= e2.start`. A `DF` edge is created only when no correlated event `e3` is fully between them:

```cypher
MATCH (t:Entity)<-[:CORR]-(e1:Event {Type: 'Task'})
MATCH (t)<-[:CORR]-(e2:Event {Type: 'Task'})
WHERE e1.event_id <> e2.event_id
  AND e1.end <= e2.start
  AND NOT EXISTS {
    MATCH (t)<-[:CORR]-(e3:Event {Type: 'Task'})
    WHERE e3.event_id <> e1.event_id
      AND e3.event_id <> e2.event_id
      AND e1.end <= e3.start
      AND e3.end <= e2.start
  }
MERGE (e1)-[:DF {perspective_id: t.id, type: t.type}]->(e2);
```

Overlapping intervals are not ordered by `DF`. This is essential for interpreting handover exclusions and parallel collaboration.

## Capability loading

Task and robot capability cells may contain semicolon-separated sets, for example `movement;localization`. The loader splits and trims each item before creating `REQ` and `HAS` relationships.

## Minimal schema validation

```cypher
MATCH (e:Event)
WHERE NOT e.Type IN ['Task', 'Control']
RETURN e;
```

```cypher
MATCH (e:Event {Type:'Task'})
WHERE NOT EXISTS { MATCH (e)-[:CORR]->(:Entity {type:'Robot'}) }
   OR NOT EXISTS { MATCH (e)-[:CORR]->(:Entity {type:'Mission'}) }
RETURN e;
```

```cypher
MATCH (e:Event {Type:'Control'})-[:CORR]->(objective:Entity)
WHERE objective.type IN ['Mission', 'Segment']
RETURN e, objective;
```

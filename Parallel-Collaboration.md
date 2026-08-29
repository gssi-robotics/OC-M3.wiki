# Parallel Collaboration

## Paper definition

Two distinct objective instances are in parallel collaboration when their execution intervals overlap and the union of their robot teams contains more than one robot.

For objective `o`:

```text
start(o) = min Task.start
end(o)   = max Task.end
team(o)  = robots executing Tasks correlated with o
```

The pair is unordered and emitted once.

## Authoritative queries

| Level | Python method | Catalogue key | Tuple |
| --- | --- | --- | --- |
| Mission | `parallel_collaboration_mission()` | `parallel_collaboration_mission` | `<m_1,m_2>` |
| Segment | `parallel_collaboration_segment()` | `parallel_collaboration_segment` | `<s_1,s_2,m>` |

Parallel collaboration is the only paper structure with separate Mission and Segment builder methods because the Segment query must also bind a common parent Mission.

## Mission definition-to-Cypher mapping

| Paper condition | Cypher implementation |
| --- | --- |
| Distinct unordered pair | `m1.id < m2.id` |
| Task-derived interval | `min(e.start)` and `max(e.end)` over Task events correlated with each Mission |
| Positive overlap | `start1 < end2 AND start2 < end1` |
| Team sets | Distinct Robot entities reached through Task `CORR` relationships |
| Multiple robots in union | `unionTeamSize > 1` |

## Segment definition-to-Cypher mapping

The Segment query uses the same interval, overlap, and team conditions, plus:

```cypher
MATCH (s1:Entity)-[:PART_OF]->(m:Entity)<-[:PART_OF]-(s2:Entity)
WHERE s1.type = 'Segment'
  AND s2.type = 'Segment'
  AND m.type = 'Mission'
  AND s1.id < s2.id
```

Segments belonging to different Missions are never one parallel Segment occurrence.

## Returned evidence

Both queries return objective intervals, overlap interval, `overlapDuration`, both teams, `sharedRobots`, `robotCompetition`, `sharedRequiredCapabilities`, and `sharedCapabilityProviders`.

For shared required capability `c`:

```text
sharedProviders(o1,o2,c) = providers(c) ∩ team(o1) ∩ team(o2)
```

The query implements this by retaining robots in `sharedRobots` that have a `HAS` relationship to `c`.

## Counting semantics

Parallel collaboration counts unique unordered objective pairs, not the number of objectives participating in any overlap. With ten Missions, if four Missions overlap pairwise, the number of occurrences depends on the actual overlapping pairs and is not automatically four.

## Synchronization is separate

`synchronization_diagnostics_parallel_segments()` is a diagnostic query, not a fifth collaboration structure. It identifies a downstream mission-only Task after overlapping Segment branches and returns synchronization delay and branch waiting values.

## Validation queries

Mission intervals:

```cypher
MATCH (mission:Entity {type:'Mission'})<-[:CORR]-(event:Event {Type:'Task'})
RETURN mission.id AS mission,
       min(event.start) AS start,
       max(event.end) AS end
ORDER BY mission;
```

Segment parent consistency:

```cypher
MATCH (s1:Entity {type:'Segment'})-[:PART_OF]->(mission:Entity {type:'Mission'})
      <-[:PART_OF]-(s2:Entity {type:'Segment'})
WHERE s1.id < s2.id
RETURN mission.id, s1.id, s2.id;
```

Touching intervals are not counted because overlap uses strict `<`, not `<=`.

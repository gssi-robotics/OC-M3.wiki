# Collaboration Structure Cypher Catalogue

This document contains the complete executable occurrence queries representing the four collaboration structures defined in the paper. Mission and Segment variants are shown separately, producing eight unique queries.

> **Source of truth.** The Cypher below is generated directly from `query-lib/collab_patterns.py`. Do not edit query bodies manually; regenerate the catalogue after changing the query builder. The surrounding reproduction guide identifies the source revision used for each paper snapshot.

## Reading the catalogue

- All structure events are `Event.Type = 'Task'`.
- `DF.type` and `DF.perspective_id` bind every directly-follows edge to its intended Mission, Segment, or Robot perspective.
- Control events are returned as explanatory context but do not determine structure occurrence.
- Durations and transitions are returned in seconds.
- Run each query against the selected execution database; no query parameter is required.

## Query index

- [Robot Handover - Mission](#robot-handover-mission)
- [Robot Handover - Segment](#robot-handover-segment)
- [Objective Switch - Mission](#objective-switch-mission)
- [Objective Switch - Segment](#objective-switch-segment)
- [Capability-Driven Return - Mission](#capability-driven-return-mission)
- [Capability-Driven Return - Segment](#capability-driven-return-segment)
- [Parallel Collaboration - Mission](#parallel-collaboration-mission)
- [Parallel Collaboration - Segment](#parallel-collaboration-segment)

For the condition-by-condition paper mapping and modeling caveats, see [Collaboration Query Mapping](Collaboration-Query-Mapping).

<a id="robot-handover-mission"></a>
## Robot Handover - Mission

**Represented structure:** `e_i ->_m e_j`, different executing robots, excluding source continuation and pre-existing target participation in parallel.

**Authoritative builder:** `factory.robot_handover('Mission')`

```cypher
MATCH (e_i:Event)-[df:DF]->(e_j:Event)
MATCH (e_i:Event)-[:CORR]->(o:Entity)<-[:CORR]-(e_j:Event)
MATCH (e_i:Event)-[:CORR]->(ro_i:Entity)
MATCH (e_j:Event)-[:CORR]->(ro_j:Entity)
WHERE o.type = 'Mission' AND ro_i.type = 'Robot'
  AND ro_j.type = 'Robot' AND df.type = 'Mission' AND toString(df.perspective_id) = toString(o.id) AND ro_i <> ro_j
  AND e_i.Type = 'Task' AND e_j.Type = 'Task'
  AND NOT EXISTS {
    MATCH (e_i:Event)-[df_ro_ik:DF]->(e_k:Event)
    MATCH (e_k:Event)-[:CORR]->(o:Entity)
    MATCH (e_k:Event)-[:CORR]->(ro_i:Entity)
    WHERE df_ro_ik.type = 'Robot' AND toString(df_ro_ik.perspective_id) = toString(ro_i.id)
      AND e_k.start IS NOT NULL
      AND e_k.end IS NOT NULL
      AND e_j.start IS NOT NULL
      AND e_j.end IS NOT NULL
      AND e_k.start < e_j.end
      AND e_j.start < e_k.end
  }
  AND NOT EXISTS {
    MATCH (e_l:Event)-[df_ro_lj:DF]->(e_j:Event)
    MATCH (e_l:Event)-[:CORR]->(o:Entity)
    MATCH (e_l:Event)-[:CORR]->(ro_j:Entity)
    WHERE df_ro_lj.type = 'Robot' AND toString(df_ro_lj.perspective_id) = toString(ro_j.id)
      AND e_l.start IS NOT NULL
      AND e_l.end IS NOT NULL
      AND e_i.start IS NOT NULL
      AND e_i.end IS NOT NULL
      AND e_l.start < e_i.end
      AND e_i.start < e_l.end
  }
WITH e_i, e_j, o, ro_i, ro_j, df, coalesce(df.transitionTimeSeconds, duration.inSeconds(e_i.end, e_j.start).seconds) AS transitionTime,
  [(ro_i)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_i.start
AND NOT EXISTS {
  MATCH (ro_i)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_i.start
} | ce] AS fromTaskPreparationEvents,
  [(ro_j)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_j.start
AND NOT EXISTS {
  MATCH (ro_j)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_j.start
} | ce] AS toTaskPreparationEvents,
  [(ro_i)<-[:CORR]-(ce:Event)
    WHERE ce.Type = 'Control' AND ce.start IS NOT NULL AND ce.end IS NOT NULL
      AND ce.start <= e_j.start AND e_i.end <= ce.end | ce] AS fromRobotControlEvents,
  [(ro_j)<-[:CORR]-(ce:Event)
    WHERE ce.Type = 'Control' AND ce.start IS NOT NULL AND ce.end IS NOT NULL
      AND ce.start <= e_j.start AND e_i.end <= ce.end | ce] AS toRobotControlEvents
CALL (e_j, ro_i) {
  OPTIONAL MATCH (e_j)-[:REQ]->(targetCapability:Capability)
  WITH ro_i, collect(DISTINCT targetCapability) AS targetRequiredCapabilities
  RETURN targetRequiredCapabilities,
    [capability IN targetRequiredCapabilities
      WHERE NOT EXISTS { MATCH (ro_i)-[:HAS]->(capability) } | capability
    ] AS sourceMissingTargetCapabilities
}
RETURN e_i, e_j, o AS objective, ro_i AS fromRobot, ro_j AS toRobot,
  transitionTime, fromTaskPreparationEvents, toTaskPreparationEvents,
  fromRobotControlEvents, toRobotControlEvents,
  targetRequiredCapabilities, sourceMissingTargetCapabilities,
  size(targetRequiredCapabilities) > 0 AND
    size(sourceMissingTargetCapabilities) > 0 AS capabilityDriven,
  e_i.activity AS fromActivity, e_j.activity AS toActivity
ORDER BY objective.id, e_i.start
```

<a id="robot-handover-segment"></a>
## Robot Handover - Segment

**Represented structure:** `e_i ->_s e_j`, different executing robots, with the same concurrency exclusions at Segment level.

**Authoritative builder:** `factory.robot_handover('Segment')`

```cypher
MATCH (e_i:Event)-[df:DF]->(e_j:Event)
MATCH (e_i:Event)-[:CORR]->(o:Entity)<-[:CORR]-(e_j:Event)
MATCH (e_i:Event)-[:CORR]->(ro_i:Entity)
MATCH (e_j:Event)-[:CORR]->(ro_j:Entity)
WHERE o.type = 'Segment' AND ro_i.type = 'Robot'
  AND ro_j.type = 'Robot' AND df.type = 'Segment' AND toString(df.perspective_id) = toString(o.id) AND ro_i <> ro_j
  AND e_i.Type = 'Task' AND e_j.Type = 'Task'
  AND NOT EXISTS {
    MATCH (e_i:Event)-[df_ro_ik:DF]->(e_k:Event)
    MATCH (e_k:Event)-[:CORR]->(o:Entity)
    MATCH (e_k:Event)-[:CORR]->(ro_i:Entity)
    WHERE df_ro_ik.type = 'Robot' AND toString(df_ro_ik.perspective_id) = toString(ro_i.id)
      AND e_k.start IS NOT NULL
      AND e_k.end IS NOT NULL
      AND e_j.start IS NOT NULL
      AND e_j.end IS NOT NULL
      AND e_k.start < e_j.end
      AND e_j.start < e_k.end
  }
  AND NOT EXISTS {
    MATCH (e_l:Event)-[df_ro_lj:DF]->(e_j:Event)
    MATCH (e_l:Event)-[:CORR]->(o:Entity)
    MATCH (e_l:Event)-[:CORR]->(ro_j:Entity)
    WHERE df_ro_lj.type = 'Robot' AND toString(df_ro_lj.perspective_id) = toString(ro_j.id)
      AND e_l.start IS NOT NULL
      AND e_l.end IS NOT NULL
      AND e_i.start IS NOT NULL
      AND e_i.end IS NOT NULL
      AND e_l.start < e_i.end
      AND e_i.start < e_l.end
  }
WITH e_i, e_j, o, ro_i, ro_j, df, coalesce(df.transitionTimeSeconds, duration.inSeconds(e_i.end, e_j.start).seconds) AS transitionTime,
  [(ro_i)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_i.start
AND NOT EXISTS {
  MATCH (ro_i)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_i.start
} | ce] AS fromTaskPreparationEvents,
  [(ro_j)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_j.start
AND NOT EXISTS {
  MATCH (ro_j)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_j.start
} | ce] AS toTaskPreparationEvents,
  [(ro_i)<-[:CORR]-(ce:Event)
    WHERE ce.Type = 'Control' AND ce.start IS NOT NULL AND ce.end IS NOT NULL
      AND ce.start <= e_j.start AND e_i.end <= ce.end | ce] AS fromRobotControlEvents,
  [(ro_j)<-[:CORR]-(ce:Event)
    WHERE ce.Type = 'Control' AND ce.start IS NOT NULL AND ce.end IS NOT NULL
      AND ce.start <= e_j.start AND e_i.end <= ce.end | ce] AS toRobotControlEvents
CALL (e_j, ro_i) {
  OPTIONAL MATCH (e_j)-[:REQ]->(targetCapability:Capability)
  WITH ro_i, collect(DISTINCT targetCapability) AS targetRequiredCapabilities
  RETURN targetRequiredCapabilities,
    [capability IN targetRequiredCapabilities
      WHERE NOT EXISTS { MATCH (ro_i)-[:HAS]->(capability) } | capability
    ] AS sourceMissingTargetCapabilities
}
RETURN e_i, e_j, o AS objective, ro_i AS fromRobot, ro_j AS toRobot,
  transitionTime, fromTaskPreparationEvents, toTaskPreparationEvents,
  fromRobotControlEvents, toRobotControlEvents,
  targetRequiredCapabilities, sourceMissingTargetCapabilities,
  size(targetRequiredCapabilities) > 0 AND
    size(sourceMissingTargetCapabilities) > 0 AS capabilityDriven,
  e_i.activity AS fromActivity, e_j.activity AS toActivity
ORDER BY objective.id, e_i.start
```

<a id="objective-switch-mission"></a>
## Objective Switch - Mission

**Represented structure:** `e_i ->_r e_j` for the same robot, where the Task events correlate with different Missions.

**Authoritative builder:** `factory.objective_switch('Mission')`

```cypher
MATCH (e_i:Event)-[df:DF]->(e_j:Event)
    MATCH (e_i:Event)-[:CORR]->(ro:Entity)<-[:CORR]-(e_j:Event)
    MATCH (e_i:Event)-[:CORR]->(o_i:Entity)
    MATCH (e_j:Event)-[:CORR]->(o_j:Entity)
    WHERE ro.type = 'Robot'
      AND o_i.type = 'Mission'
      AND o_j.type = 'Mission'
      AND e_i.Type = 'Task' AND e_j.Type = 'Task'
      AND df.type = 'Robot' AND toString(df.perspective_id) = toString(ro.id)
      AND o_i <> o_j
    WITH e_i, e_j, ro, o_i, o_j, df, coalesce(df.transitionTimeSeconds, duration.inSeconds(e_i.end, e_j.start).seconds) AS switchTime,
      [(ro)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_i.start
AND NOT EXISTS {
  MATCH (ro)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_i.start
} | ce] AS fromTaskPreparationEvents,
      [(ro)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_j.start
AND NOT EXISTS {
  MATCH (ro)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_j.start
} | ce] AS toTaskPreparationEvents,
      [(ro)<-[:CORR]-(ce:Event)
        WHERE ce.Type = 'Control' AND ce.start IS NOT NULL AND ce.end IS NOT NULL
          AND ce.start <= e_j.start AND e_i.end <= ce.end | ce] AS controlEvents
    RETURN e_i, e_j, ro AS robot, o_i AS fromObjective, o_j AS toObjective,
      switchTime, fromTaskPreparationEvents, toTaskPreparationEvents, controlEvents,
      e_i.activity AS fromActivity, e_j.activity AS toActivity
    ORDER BY robot.id, e_i.start
```

<a id="objective-switch-segment"></a>
## Objective Switch - Segment

**Represented structure:** `e_i ->_r e_j` for the same robot, where the Task events correlate with different Segments.

**Authoritative builder:** `factory.objective_switch('Segment')`

```cypher
MATCH (e_i:Event)-[df:DF]->(e_j:Event)
    MATCH (e_i:Event)-[:CORR]->(ro:Entity)<-[:CORR]-(e_j:Event)
    MATCH (e_i:Event)-[:CORR]->(o_i:Entity)
    MATCH (e_j:Event)-[:CORR]->(o_j:Entity)
    WHERE ro.type = 'Robot'
      AND o_i.type = 'Segment'
      AND o_j.type = 'Segment'
      AND e_i.Type = 'Task' AND e_j.Type = 'Task'
      AND df.type = 'Robot' AND toString(df.perspective_id) = toString(ro.id)
      AND o_i <> o_j
    WITH e_i, e_j, ro, o_i, o_j, df, coalesce(df.transitionTimeSeconds, duration.inSeconds(e_i.end, e_j.start).seconds) AS switchTime,
      [(ro)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_i.start
AND NOT EXISTS {
  MATCH (ro)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_i.start
} | ce] AS fromTaskPreparationEvents,
      [(ro)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_j.start
AND NOT EXISTS {
  MATCH (ro)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_j.start
} | ce] AS toTaskPreparationEvents,
      [(ro)<-[:CORR]-(ce:Event)
        WHERE ce.Type = 'Control' AND ce.start IS NOT NULL AND ce.end IS NOT NULL
          AND ce.start <= e_j.start AND e_i.end <= ce.end | ce] AS controlEvents
    RETURN e_i, e_j, ro AS robot, o_i AS fromObjective, o_j AS toObjective,
      switchTime, fromTaskPreparationEvents, toTaskPreparationEvents, controlEvents,
      e_i.activity AS fromActivity, e_j.activity AS toActivity
    ORDER BY robot.id, e_i.start
```

<a id="capability-driven-return-mission"></a>
## Capability-Driven Return - Mission

**Represented structure:** Mission Task chain `e_i ->_m e_j ->_m e_k` with robot sequence `A-B-A` and a non-empty explaining capability set. The shared-Segment guard applies when all events have Segment correlations.

**Authoritative builder:** `factory.capability_driven_return('Mission')`

```cypher
MATCH (e_i:Event)-[df_ij:DF]->(e_j:Event)-[df_jk:DF]->(e_k:Event)
    MATCH (e_i:Event)-[:CORR]->(o:Entity)<-[:CORR]-(e_j:Event)
    MATCH (e_k:Event)-[:CORR]->(o)
    MATCH (e_i:Event)-[:CORR]->(ro_a:Entity)<-[:CORR]-(e_k:Event)
    MATCH (e_j:Event)-[:CORR]->(ro_b:Entity)
    MATCH (e_j:Event)-[:REQ]->(c:Capability)<-[:HAS]-(ro_b:Entity)
    WHERE o.type = 'Mission' AND ro_a.type = 'Robot'
      AND ro_b.type = 'Robot' AND df_ij.type = 'Mission' AND toString(df_ij.perspective_id) = toString(o.id) AND df_jk.type = 'Mission' AND toString(df_jk.perspective_id) = toString(o.id) AND ro_a <> ro_b
      AND e_i.Type = 'Task' AND e_j.Type = 'Task'
      AND e_k.Type = 'Task'
      AND NOT (ro_a)-[:HAS]->(c)

      AND (
        NOT (EXISTS { MATCH (e_i:Event)-[:CORR]->(segment_e_i:Entity) WHERE segment_e_i.type = 'Segment' } AND EXISTS { MATCH (e_j:Event)-[:CORR]->(segment_e_j:Entity) WHERE segment_e_j.type = 'Segment' } AND EXISTS { MATCH (e_k:Event)-[:CORR]->(segment_e_k:Entity) WHERE segment_e_k.type = 'Segment' })
        OR EXISTS {
          MATCH (e_i:Event)-[:CORR]->(shared_segment:Entity)
          MATCH (e_j:Event)-[:CORR]->(shared_segment)
          MATCH (e_k:Event)-[:CORR]->(shared_segment)
          WHERE shared_segment.type = 'Segment'
        }
      )
    WITH e_i, e_j, e_k, o, ro_a, ro_b, df_ij, df_jk,
      collect(DISTINCT c) AS missingCapabilitiesForReturningRobot
    WHERE size(missingCapabilitiesForReturningRobot) > 0
    WITH e_i, e_j, e_k, o, ro_a, ro_b,
      missingCapabilitiesForReturningRobot,
      coalesce(df_ij.transitionTimeSeconds, duration.inSeconds(e_i.end, e_j.start).seconds) AS transitionToIntermediate,
      coalesce(df_jk.transitionTimeSeconds, duration.inSeconds(e_j.end, e_k.start).seconds) AS transitionBack,
      duration.inSeconds(e_j.start, e_j.end).seconds AS intermediateDuration
    RETURN e_i, e_j, e_k, o AS objective,
      ro_a AS returningRobot, ro_b AS intermediateRobot,
      missingCapabilitiesForReturningRobot AS capabilities,
      [(ro_a)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_i.start
AND NOT EXISTS {
  MATCH (ro_a)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_i.start
} | ce] AS firstTaskPreparationEvents,
      [(ro_b)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_j.start
AND NOT EXISTS {
  MATCH (ro_b)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_j.start
} | ce] AS intermediateTaskPreparationEvents,
      [(ro_a)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_k.start
AND NOT EXISTS {
  MATCH (ro_a)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_k.start
} | ce] AS returnTaskPreparationEvents,
      transitionToIntermediate, transitionBack,
      e_j.activity AS intermediateActivity,
      intermediateDuration,
      duration.inSeconds(e_i.end, e_k.start).seconds AS returnTime
    ORDER BY objective.id, e_i.start
```

<a id="capability-driven-return-segment"></a>
## Capability-Driven Return - Segment

**Represented structure:** Segment Task chain `e_i ->_s e_j ->_s e_k` with robot sequence `A-B-A` and a non-empty explaining capability set.

**Authoritative builder:** `factory.capability_driven_return('Segment')`

```cypher
MATCH (e_i:Event)-[df_ij:DF]->(e_j:Event)-[df_jk:DF]->(e_k:Event)
    MATCH (e_i:Event)-[:CORR]->(o:Entity)<-[:CORR]-(e_j:Event)
    MATCH (e_k:Event)-[:CORR]->(o)
    MATCH (e_i:Event)-[:CORR]->(ro_a:Entity)<-[:CORR]-(e_k:Event)
    MATCH (e_j:Event)-[:CORR]->(ro_b:Entity)
    MATCH (e_j:Event)-[:REQ]->(c:Capability)<-[:HAS]-(ro_b:Entity)
    WHERE o.type = 'Segment' AND ro_a.type = 'Robot'
      AND ro_b.type = 'Robot' AND df_ij.type = 'Segment' AND toString(df_ij.perspective_id) = toString(o.id) AND df_jk.type = 'Segment' AND toString(df_jk.perspective_id) = toString(o.id) AND ro_a <> ro_b
      AND e_i.Type = 'Task' AND e_j.Type = 'Task'
      AND e_k.Type = 'Task'
      AND NOT (ro_a)-[:HAS]->(c)

    WITH e_i, e_j, e_k, o, ro_a, ro_b, df_ij, df_jk,
      collect(DISTINCT c) AS missingCapabilitiesForReturningRobot
    WHERE size(missingCapabilitiesForReturningRobot) > 0
    WITH e_i, e_j, e_k, o, ro_a, ro_b,
      missingCapabilitiesForReturningRobot,
      coalesce(df_ij.transitionTimeSeconds, duration.inSeconds(e_i.end, e_j.start).seconds) AS transitionToIntermediate,
      coalesce(df_jk.transitionTimeSeconds, duration.inSeconds(e_j.end, e_k.start).seconds) AS transitionBack,
      duration.inSeconds(e_j.start, e_j.end).seconds AS intermediateDuration
    RETURN e_i, e_j, e_k, o AS objective,
      ro_a AS returningRobot, ro_b AS intermediateRobot,
      missingCapabilitiesForReturningRobot AS capabilities,
      [(ro_a)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_i.start
AND NOT EXISTS {
  MATCH (ro_a)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_i.start
} | ce] AS firstTaskPreparationEvents,
      [(ro_b)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_j.start
AND NOT EXISTS {
  MATCH (ro_b)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_j.start
} | ce] AS intermediateTaskPreparationEvents,
      [(ro_a)<-[:CORR]-(ce:Event)
WHERE ce.Type = 'Control'
AND ce.start IS NOT NULL AND ce.end IS NOT NULL
AND ce.end <= e_k.start
AND NOT EXISTS {
  MATCH (ro_a)<-[:CORR]-(priorTask:Event)
  WHERE priorTask.Type = 'Task'
    AND priorTask.end > ce.end
    AND priorTask.end <= e_k.start
} | ce] AS returnTaskPreparationEvents,
      transitionToIntermediate, transitionBack,
      e_j.activity AS intermediateActivity,
      intermediateDuration,
      duration.inSeconds(e_i.end, e_k.start).seconds AS returnTime
    ORDER BY objective.id, e_i.start
```

<a id="parallel-collaboration-mission"></a>
## Parallel Collaboration - Mission

**Represented structure:** Two distinct Missions have positively overlapping Task intervals and a robot-team union containing more than one robot. Each unordered pair is returned once.

**Authoritative builder:** `factory.parallel_collaboration_mission()`

```cypher
MATCH (m1:Entity), (m2:Entity)
WHERE m1.type = 'Mission'
AND m2.type = 'Mission'
AND m1.id < m2.id
MATCH (m1:Entity)<-[:CORR]-(e1:Event)
WHERE e1.Type = 'Task'
WITH m1, m2, min(e1.start) AS start1, max(e1.end) AS end1
MATCH (m2:Entity)<-[:CORR]-(e2:Event)
WHERE e2.Type = 'Task'
WITH m1, m2, start1, end1, min(e2.start) AS start2, max(e2.end) AS end2
WHERE start1 < end2 AND start2 < end1
MATCH (m1:Entity)<-[:CORR]-(ev1:Event)-[:CORR]->(r1:Entity)
WHERE r1.type = 'Robot' AND ev1.Type = 'Task'
WITH m1, m2, start1, end1, start2, end2, collect(DISTINCT r1) AS team1
MATCH (m2:Entity)<-[:CORR]-(ev2:Event)-[:CORR]->(r2:Entity)
WHERE r2.type = 'Robot' AND ev2.Type = 'Task'
WITH
m1, m2, start1, end1, start2, end2, team1, collect(DISTINCT r2) AS team2
OPTIONAL MATCH (m1:Entity)<-[:CORR]-(reqEvent1:Event)-[:REQ]->(cap1:Capability)
WHERE reqEvent1.Type = 'Task'
WITH m1, m2, start1, end1, start2, end2, team1, team2, collect(DISTINCT cap1) AS req1
OPTIONAL MATCH (m2:Entity)<-[:CORR]-(reqEvent2:Event)-[:REQ]->(cap2:Capability)
WHERE reqEvent2.Type = 'Task'
WITH m1, m2, start1, end1, start2, end2, team1, team2, req1, collect(DISTINCT cap2) AS req2
WITH m1, m2, start1, end1, start2, end2, team1, team2,
size(team1) + size([r IN team2 WHERE NOT r IN team1]) AS unionTeamSize,
[r IN team1 WHERE r IN team2] AS sharedRobots,
[c IN req1 WHERE c IN req2] AS sharedRequiredCapabilities,
CASE WHEN start1 >= start2 THEN start1 ELSE start2 END AS overlapStart,
CASE WHEN end1 <= end2 THEN end1 ELSE end2 END AS overlapEnd
WHERE unionTeamSize > 1
RETURN m1 AS mission1, m2 AS mission2, team1, team2, sharedRobots, 
size(sharedRobots) AS robotCompetition, sharedRequiredCapabilities,
[c IN sharedRequiredCapabilities |
  {capability: c, providers: [r IN sharedRobots WHERE EXISTS { MATCH (r)-[:HAS]->(c) } | r]}]
  AS sharedCapabilityProviders,
start1, end1,
start2, end2, overlapStart, overlapEnd, duration.inSeconds(overlapStart, overlapEnd).seconds AS overlapDuration
ORDER BY mission1.id, mission2.id
```

<a id="parallel-collaboration-segment"></a>
## Parallel Collaboration - Segment

**Represented structure:** Two distinct Segments of the same Mission have positively overlapping Task intervals and a robot-team union containing more than one robot. Each unordered pair is returned once.

**Authoritative builder:** `factory.parallel_collaboration_segment()`

```cypher
MATCH (s1:Entity)-[:PART_OF]->(m:Entity)<-[:PART_OF]-(s2:Entity)
WHERE s1.type = 'Segment'
AND s2.type = 'Segment'
AND m.type = 'Mission'
AND s1.id < s2.id
MATCH (s1:Entity)<-[:CORR]-(e1:Event)
WHERE e1.Type = 'Task'
WITH s1, s2, m, min(e1.start) AS start1, max(e1.end) AS end1
MATCH (s2:Entity)<-[:CORR]-(e2:Event)
WHERE e2.Type = 'Task'
WITH s1, s2, m, start1, end1, min(e2.start) AS start2, max(e2.end) AS end2
WHERE start1 < end2 AND start2 < end1
MATCH (s1:Entity)<-[:CORR]-(ev1:Event)-[:CORR]->(r1:Entity)
WHERE r1.type = 'Robot' AND ev1.Type = 'Task'
WITH s1, s2, m, start1, end1, start2, end2, collect(DISTINCT r1) AS team1
MATCH (s2:Entity)<-[:CORR]-(ev2:Event)-[:CORR]->(r2:Entity)
WHERE r2.type = 'Robot' AND ev2.Type = 'Task'
WITH s1, s2, m, start1, end1, start2, end2, team1, collect(DISTINCT r2) AS team2
OPTIONAL MATCH (s1:Entity)<-[:CORR]-(reqEvent1:Event)-[:REQ]->(cap1:Capability)
WHERE reqEvent1.Type = 'Task'
WITH s1, s2, m, start1, end1, start2, end2, team1, team2, collect(DISTINCT cap1) AS req1
OPTIONAL MATCH (s2:Entity)<-[:CORR]-(reqEvent2:Event)-[:REQ]->(cap2:Capability)
WHERE reqEvent2.Type = 'Task'
WITH s1, s2, m, start1, end1, start2, end2, team1, team2, req1, collect(DISTINCT cap2) AS req2
WITH s1, s2, m, start1, end1, start2, end2, team1, team2,
size(team1) + size([r IN team2 WHERE NOT r IN team1]) AS unionTeamSize,
[r IN team1 WHERE r IN team2] AS sharedRobots,
[c IN req1 WHERE c IN req2] AS sharedRequiredCapabilities,
CASE WHEN start1 >= start2 THEN start1 ELSE start2 END AS overlapStart,
CASE WHEN end1 <= end2 THEN end1 ELSE end2 END AS overlapEnd
WHERE unionTeamSize > 1
RETURN s1 AS segment1, s2 AS segment2, m AS mission, 
    team1, team2, sharedRobots, size(sharedRobots) AS robotCompetition,
    sharedRequiredCapabilities,
    [c IN sharedRequiredCapabilities |
      {capability: c, providers: [r IN sharedRobots WHERE EXISTS { MATCH (r)-[:HAS]->(c) } | r]}]
      AS sharedCapabilityProviders,
    start1, end1, start2, end2, overlapStart, overlapEnd, duration.inSeconds(overlapStart, overlapEnd).seconds AS overlapDuration
ORDER BY mission.id, segment1.id, segment2.id
```

## Regeneration check

The catalogue contains exactly the eight authoritative invocations listed above. Aggregated diagnostic queries are intentionally kept in [Analytical Indicators](Analytical-Indicators), because they compute indicators over these occurrences rather than define additional collaboration structures.

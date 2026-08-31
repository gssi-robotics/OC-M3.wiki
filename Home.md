# OC-M3 Reproducibility Wiki

OC-M3 is the supporting implementation for the journal submission **Object-Centric Collaboration Mining for Adaptive Multi-Robot Missions**. It transforms multi-robot execution logs into a Neo4j Event Knowledge Graph (EKG), instantiates the collaboration structures defined in the paper, and exports analysis-ready evaluation data.


## Start here

1. Read the [Reproduction Guide](Reproduction-Guide) to construct the EKGs and export the results.
2. Use the [EKG Data Model](EKG-Data-Model) to verify labels, properties, and relationships.
3. Consult the [Collaboration Query Mapping](Collaboration-Query-Mapping) for the one-to-one paper-to-Cypher mapping.
4. Open the [Complete Cypher Catalogue](Collaboration-Structure-Cypher-Catalogue) for all eight executable occurrence queries in one document.
5. Use [Analytical Indicators](Analytical-Indicators) to map paper formulas to diagnostic query methods.
6. Compare a reproduced run with [Expected Results](Expected-Results).

## Collaboration structures

| Paper structure | Authoritative query builder | Query catalogue keys | Documentation |
| --- | --- | --- | --- |
| Robot handover | `robot_handover(objective_type)` | `handover_mission`, `handover_segment` | [Robot Handover](Robot-Handover) |
| Objective switch | `objective_switch(objective_type)` | `objective_switch_mission`, `objective_switch_segment` | [Objective Switch](Objective-Switch) |
| Capability-driven return | `capability_driven_return(objective_type)` | `capability_driven_return_mission`, `capability_driven_return_segment` | [Capability-Driven Return](Capability-Driven-Return) |
| Parallel collaboration | `parallel_collaboration_mission()` and `parallel_collaboration_segment()` | `parallel_collaboration_mission`, `parallel_collaboration_segment` | [Parallel Collaboration](Parallel-Collaboration) |

The authoritative implementation is [`query-lib/collab_patterns.py`](https://github.com/gssi-robotics/OC-M3/blob/753e2f71af176bcfd4d4b84a49948206a7cbd2cc/query-lib/collab_patterns.py). The wiki explains the queries but does not replace that executable source.

## Scope of the evaluation

The evaluation asks whether object-centric collaboration structures and indicators can **characterize and explain execution behavior induced by different task-allocation strategies**. It does not rank or optimize the allocation algorithms.

The evaluated scenarios are Agriculture, Cleaning, and Order Management. Each is executed with Random Feasible, Greedy Location-Based, and Greedy Capability-Preserving allocation.

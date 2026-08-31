# Collaboration Query Mapping

Every collaboration structure defined in Section 5 of the paper maps to one authoritative occurrence-query entry point in `CollaborationPatternCypher`.

For the complete executable Cypher, including both Mission and Segment variants without abbreviated blocks, use the [Collaboration Structure Cypher Catalogue](Collaboration-Structure-Cypher-Catalogue).

## One-to-one mapping

| Structure definition | Query method | Mission invocation | Segment invocation | Occurrence tuple |
| --- | --- | --- | --- | --- |
| `handover(e_i,e_j)` | `robot_handover(objective_type)` | `robot_handover('Mission')` | `robot_handover('Segment')` | `<e_i,e_j,o,ro_i,ro_j>` |
| `switch(e_i,e_j)` | `objective_switch(objective_type)` | `objective_switch('Mission')` | `objective_switch('Segment')` | `<e_i,e_j,ro,o_i,o_j>` |
| `capReturn(e_i,e_j,e_k)` | `capability_driven_return(objective_type)` | `capability_driven_return('Mission')` | `capability_driven_return('Segment')` | `<e_i,e_j,e_k,o,ro_a,ro_b,C>` |
| `parallelColl(o_1,o_2)` | Dedicated methods by level | `parallel_collaboration_mission()` | `parallel_collaboration_segment()` | `<m_1,m_2>` or `<s_1,s_2,m>` |

## Application catalogue keys

```text
Occurrences
├── handover_mission
├── handover_segment
├── objective_switch_mission
├── objective_switch_segment
├── capability_driven_return_mission
├── capability_driven_return_segment
├── parallel_collaboration_mission
└── parallel_collaboration_segment
```

The catalogue is constructed by `build_pattern_catalog()` in `app/collaboration/collaboration_data.py`. The UI does not maintain alternative definitions.

## Print the exact occurrence Cypher

```bash
python query-lib/collab_patterns.py > collaboration-query-catalogue.cypher
```

To print one query:

```bash
python - <<'PY'
import importlib.util
import sys
from pathlib import Path

path = Path('query-lib/collab_patterns.py')
spec = importlib.util.spec_from_file_location('collab_patterns', path)
module = importlib.util.module_from_spec(spec)
sys.modules[spec.name] = module
spec.loader.exec_module(module)

factory = module.CollaborationPatternCypher()
print(factory.robot_handover('Mission'))
PY
```

Replace the final invocation with the method documented on the structure page.

Diagnostic query generation is documented in [Analytical Indicators](Analytical-Indicators) and [Reproduction Guide](Reproduction-Guide#print-the-exact-cypher-catalogue).

## Shared conventions

- `objective_type` is exactly `Mission` or `Segment`.
- Pattern events are filtered with `Event.Type = 'Task'`.
- A `DF` match is accepted only when `df.type` and `df.perspective_id` identify the intended entity.
- Temporal outputs use seconds.
- Control events enrich transition context but do not participate in Task-only structure detection.
- Returned Neo4j nodes preserve event and entity properties for occurrence-level validation.

## Detailed mappings

- [Robot Handover](Robot-Handover)
- [Objective Switch](Objective-Switch)
- [Capability-Driven Return](Capability-Driven-Return)
- [Parallel Collaboration](Parallel-Collaboration)

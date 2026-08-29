# Reproduction Guide

This guide reproduces the EKG construction, collaboration-structure extraction, and evaluation export described in the paper.

## 1. Pin the implementation

```bash
git clone https://github.com/gssi-robotics/OC-M3.git
cd OC-M3
git checkout 753e2f71af176bcfd4d4b84a49948206a7cbd2cc
```

Record any later commit used for a reproduction. Query results may change when pattern definitions or data-loading semantics change.

## 2. Install dependencies

Required software:

- Python 3.10 or newer
- Neo4j 5.x with multi-database support
- Graphviz, including the `dot` executable
- Python packages `streamlit`, `pandas`, `neo4j`, `plotly`, `graphviz`, and `openpyxl`

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install streamlit pandas neo4j plotly graphviz openpyxl
streamlit run app/main.py
```

The default Neo4j endpoint is `neo4j://localhost:7687`.

## 3. Identify the experimental inputs

The replication inputs are under `replication-data/`.

| Paper name | Repository suffix |
| --- | --- |
| Random Feasible | `baseline` |
| Greedy Location-Based | `closest` |
| Greedy Capability-Preserving | `capability-preserving` |

Each scenario directory contains an event table, `robot_table.csv`, `task_table.csv`, and JSON loader configurations.

| Scenario | Event tables |
| --- | --- |
| Agriculture | `agriculture_baseline.csv`, `agriculture_closest.csv`, `agriculture_capability-preserving.csv` |
| Cleaning | `cleaning_baseline.csv`, `cleaning_closest.csv`, `cleaning_capability-preserving.csv` |
| Order Management | `order_management_baseline.csv`, `order_management_closest.csv`, `order_management_capability-preserving.csv` |

## 4. Build one EKG per execution

1. Open **Load EKG**.
2. Select the scenario event table, robot table, and task table.
3. Map event ID, event type, activity, start, end, Robot, Mission, and Segment columns.
4. Confirm that event types are exactly `Task` and `Control`.
5. Confirm the capability delimiter `;` where tasks or robots provide multiple capabilities.
6. Create the EKG in its dedicated `ekg-<log-name>` database.
7. Repeat for all nine scenario-strategy combinations.

Use cleanup only when intentionally rebuilding the selected dedicated database. Stale `CORR`, `DF`, or capability relationships can invalidate a reproduction.

## 5. Validate the imported EKG

```cypher
MATCH (e:Event)
RETURN e.Type AS eventType, count(*) AS events
ORDER BY eventType;
```

```cypher
MATCH (e:Event)-[:CORR]->(n:Entity)
RETURN e.Type AS eventType, n.type AS entityType, count(*) AS correlations
ORDER BY eventType, entityType;
```

```cypher
MATCH ()-[r:DF]->()
RETURN r.type AS perspective, count(*) AS directlyFollows
ORDER BY perspective;
```

```cypher
MATCH (source:Event)-[:DF_Control]->(target:Event)
RETURN source.Type AS sourceType, target.Type AS targetType, count(*) AS transitions
ORDER BY sourceType, targetType;
```

Expected invariants:

- Task events correlate with Robot, Mission, and optionally Segment entities.
- Control events correlate with Robot entities only.
- `DF` connects Task events and stores `type` plus `perspective_id`.
- `DF_Control` captures the complete Task/Control robot sequence.
- Every `REQ` target and `HAS` target is a `Capability` node.

## 6. Print the exact Cypher catalogue

The query builders are authoritative. Generate the exact queries used by the pinned source revision with:

```bash
python query-lib/collab_patterns.py > collaboration-query-catalogue.cypher
```

The output contains all Mission and Segment occurrence queries. This is preferable to manually copying a query from the wiki when exact byte-level reproducibility is required.

Diagnostic queries are exposed by the same class through `all_diagnostic_queries(objective_type)` and the individual methods listed in [Analytical Indicators](Analytical-Indicators). They can be printed without modifying the library:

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
module.print_queries(factory.all_diagnostic_queries('Mission'))
module.print_queries(factory.all_diagnostic_queries('Segment'))
PY
```

## 7. Execute through the analysis tool

1. Open **Collaboration Analysis**.
2. Refresh the discovered EKG databases.
3. Select the database corresponding to the desired scenario and strategy.
4. Connect and inspect the occurrence and diagnostic tables.
5. Generate the evaluation dataset.
6. Download `oc_m3_collaboration_evaluation.zip`.
7. Repeat for every database and combine outputs only after adding explicit scenario and strategy columns.

The selected database is the source for all subsequent queries, tables, plots, and exports. Do not combine cached results from different databases.

## 8. Validate the structures

- [Robot Handover](Robot-Handover)
- [Objective Switch](Objective-Switch)
- [Capability-Driven Return](Capability-Driven-Return)
- [Parallel Collaboration](Parallel-Collaboration)

Compare final counts with [Expected Results](Expected-Results). Investigate differences at occurrence level before comparing aggregate tables.

## 9. Reproducibility record

Record the OC-M3 commit, paper snapshot, Neo4j/Python versions, scenario, strategy, input checksums, `log_name`, database, cleanup choice, exported ZIP checksum, filters, and row limits.

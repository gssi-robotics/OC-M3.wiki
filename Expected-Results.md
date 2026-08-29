# Expected Results


## EKG characteristics

| Scenario | Allocation | Task events | Control events | Entities | Activities | Entity types | Capabilities |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Agriculture | Random Feasible | 23 | 27 | 17 | 6 | 3 | 4 |
| Agriculture | Greedy Location-Based | 23 | 26 | 17 | 6 | 3 | 4 |
| Agriculture | Greedy Capability-Preserving | 23 | 28 | 17 | 6 | 3 | 4 |
| Cleaning | Random Feasible | 135 | 145 | 27 | 7 | 3 | 5 |
| Cleaning | Greedy Location-Based | 135 | 126 | 27 | 7 | 3 | 5 |
| Cleaning | Greedy Capability-Preserving | 135 | 151 | 27 | 7 | 3 | 5 |
| Order Management | Random Feasible | 228 | 221 | 20 | 9 | 3 | 6 |
| Order Management | Greedy Location-Based | 228 | 219 | 20 | 9 | 3 | 6 |
| Order Management | Greedy Capability-Preserving | 228 | 219 | 20 | 9 | 3 | 6 |

## Collaboration structures

| Scenario | Allocation | Perspective | Handovers | Objective switches | Capability returns | Parallel collaborations |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Agriculture | Random Feasible | Mission | 6 | 0 | 0 | 0 |
| Agriculture | Random Feasible | Segment | 8 | 9 | 0 | 26 |
| Agriculture | Greedy Location-Based | Mission | 4 | 0 | 0 | 0 |
| Agriculture | Greedy Location-Based | Segment | 9 | 9 | 0 | 28 |
| Agriculture | Greedy Capability-Preserving | Mission | 6 | 0 | 0 | 0 |
| Agriculture | Greedy Capability-Preserving | Segment | 10 | 10 | 0 | 27 |
| Cleaning | Random Feasible | Mission | 126 | 18 | 3 | 0 |
| Cleaning | Random Feasible | Segment | 104 | 106 | 14 | 139 |
| Cleaning | Greedy Location-Based | Mission | 50 | 16 | 1 | 0 |
| Cleaning | Greedy Location-Based | Segment | 86 | 92 | 10 | 139 |
| Cleaning | Greedy Capability-Preserving | Mission | 126 | 16 | 6 | 0 |
| Cleaning | Greedy Capability-Preserving | Segment | 114 | 116 | 16 | 139 |
| Order Management | Random Feasible | Mission | 63 | 56 | 0 | 14 |
| Order Management | Random Feasible | Segment | 68 | 69 | 11 | 40 |
| Order Management | Greedy Location-Based | Mission | 66 | 79 | 1 | 27 |
| Order Management | Greedy Location-Based | Segment | 61 | 63 | 14 | 40 |
| Order Management | Greedy Capability-Preserving | Mission | 69 | 57 | 0 | 16 |
| Order Management | Greedy Capability-Preserving | Segment | 73 | 72 | 9 | 40 |

## Interpretation checks

- Mission parallel collaboration is zero for Agriculture and Cleaning because their Missions do not overlap.
- Segment parallel collaboration counts unique unordered Segment pairs within the same Mission.
- Mission and Segment occurrences must be compared separately.
- Counts must be computed from complete query results, not from visualization row or edge limits.

## Troubleshooting a mismatch

1. Verify that the correct database, scenario, and strategy are active.
2. Compare EKG characteristics before pattern counts.
3. Check Task/Control typing and Mission/Segment/Robot correlations.
4. Check `DF` counts by `type` and `perspective_id`.
5. Compare occurrence identifiers using `occurrences.csv`.
6. Check capability `REQ` and `HAS` relationships for return mismatches.
7. Confirm the shared-Segment rule for Mission capability returns.
8. Confirm that the same source revision generated the query catalogue.

The paper PDF contains an in-progress evaluation narrative. Treat the numerical tables above as snapshot validation data and preserve the exact source/data versions when reporting reproduced values.

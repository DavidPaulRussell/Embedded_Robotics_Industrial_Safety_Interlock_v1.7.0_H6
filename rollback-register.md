# B09 — Rollback Register

| ID | Mechanism | Evidence | Result |
|---|---|---|---|
| RB-B09-01 | Evidence regeneration rollback: deleting generated evidence and rerunning `src/run_*.py` reproduces baseline digest (timing-stripped) | `validation/replay_baseline.json`, `validation/replay.json` | 3 cold replays identical |
| RB-B09-02 | Probe-level rollback/restore checks (where applicable in probe): Safety interlock table, 100k fail-closed cycles and 500 log-truncation checks (software e_mono). | `qualification/b09_core.json` | Recorded in metrics |
| RB-B09-03 | Production rollback | Not applicable: no production deployment; PRODUCTION HOLD remains | OPEN |

No source vault, deliverable package, or external system is modified by this execution; all writes are confined to `execution/B09_Embedded_Robotics_Industrial_Safety_Interlock/`.

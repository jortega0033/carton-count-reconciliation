# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `carton_count_reconciliation/server.py` | CR-01 | Loopback entry point and static resource allowlist. |
| `carton_count_reconciliation/manifest.py` | CR-01 | Define carton counts and scale inputs. |
| `carton_count_reconciliation/tuples.py` | CR-02 | Enumerate bounded half mixes. |
| `carton_count_reconciliation/joins.py` | CR-03 | Join counts and classify results. |
| `carton_count_reconciliation/oracle.py` | CR-04 | Compare exhaustive manifest outcomes. |
| `carton_count_reconciliation/browser.py` | CR-05 | Build reading and ambiguity review. |
| `carton_count_reconciliation/verification.py` | CR-06 | Connect offline save and receiving export. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.

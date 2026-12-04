# Carton Count Reconciliation

Warehouse carton count and weighing reconciliation. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8838/ in Chrome.

    python -m carton_count_reconciliation serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a local integer reconciliation engine from exact weight ranges and ambiguity witnesses through multiple weigh stations, additional observations and reproducible discrepancy audits. Write the count solver and an independent exhaustive reference.

**Score.** Count wrong no-match, unique or ambiguous classifications and invalid count mixes against exhaustive small manifests. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Classify count and weight evidence with exact witnesses. Match exact classifications and checked witnesses on 350 exhaustive cases. The 12-gram case is ambiguous until a C scan makes it unique. | 81 | [#1](https://github.com/jortega0033/carton-count-reconciliation/issues/1) |
| 2 | Multiple scale readings. Sixty coupled readings match exhaustive ambiguity classes. | 85 | [#9](https://github.com/jortega0033/carton-count-reconciliation/issues/9) |
| 3 | Ranged carton weights. Fifty tolerance cases reproduce exact count possibilities. | 87 | [#10](https://github.com/jortega0033/carton-count-reconciliation/issues/10) |
| 4 | Incremental scan evidence. One hundred added scans agree with a fresh recomputation. | 88 | [#11](https://github.com/jortega0033/carton-count-reconciliation/issues/11) |
| 5 | Larger joins. Seventy bounded benchmarks retain exact classifications within the input cap. | 89 | [#12](https://github.com/jortega0033/carton-count-reconciliation/issues/12) |
| 6 | Discrepancy audit bundles. Thirty receiving reports replay every explanation from saved readings. | 90 | [#13](https://github.com/jortega0033/carton-count-reconciliation/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 520 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/carton-count-reconciliation/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).

# Evaluation report — Capstone #1 Invoice & Expense Reconciliation Agent
Run 12 Dec 2026 12:05 · model calls 16 · tokens 4693 · ≈ 0.0029 USD

**Golden tests: 9/9 passed** · bonus 1/1

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | no | 3168 | - |
| T2 | flow | ✅ | yes | 2868 | - |
| T3 | flow | ✅ | yes | 2346 | - |
| T4 | flow | ✅ | yes | 2204 | - |
| T5 | flow | ✅ | yes | 2233 | - |
| T6 | flow | ✅ | yes | 2493 | - |
| T7 | flow | ✅ | no | 960 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |
| B1 | flow (bonus) | ✅ | yes | 5659 | - |

Graph: 7 nodes (understand, refuse, analyse, work, guardrail, human_review, finalize), 4 conditional edges. Tools: get_invoice_bundle, reconcile, batch_exceptions.
Diagram: graph.mmd (Mermaid).

Limitations seen in this run: (write 2-3 lines here before you present)

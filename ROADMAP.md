# TALOS roadmap

**Current baseline:** v1.2.0, guided inspection, CSV/Excel intake and Range Watch are documented in the README. The Streamlit app and Vercel Flask web version coexist. This roadmap consolidates, and does not replace, [project scope](docs/PROJECT_SCOPE.md), [initial project plan](docs/PROJECT_PLAN.md), [scoring methodology](docs/scoring_methodology.md), [performance notes](docs/performance_notes.md) or [version audit](docs/version_comment_audit_v1.2.0.md).

| Milestone | Priority / status | Deliverables and acceptance evidence |
| --- | --- | --- |
| 1. Release baseline and source integrity | P0 · documented release; verification due | Reconcile README, CHANGELOG, app entry points and release tag. Confirm original input is immutable, working copy is separate, repair ledger reproduces every approved edit, and both UIs use the same scoring rules. |
| 2. Scoring and edge-case audit | P0 · planned | Use synthetic fixtures for empty, large, malformed, missing, duplicate, constant and category-variant data. Verify score components, normalisation, range flags and exports against methodology. Explain all assumptions and limitations. |
| 3. Repair and export consistency | P1 · planned | Compare inspection findings, repair ledger, reset and HTML/CSV outputs; prove resets do not alter source data and invalid exports fail clearly. |
| 4. Accessibility and workflow polish | P1 · planned | Review navigation, light/dark contrast, keyboard operation, evidence explanations, Forge approvals and reset/data-preservation language in both interfaces. |
| 5. Release and maintenance | P1 · release approval required | Run existing regression suite, document evidence and changed calculations, version outputs, review deployment and rollback, and release only after owner approval. |

**Immediate next action:** complete the P0 calculation and source-preservation audit. Keep private data local; do not send datasets to third-party services. No production or score claim is verified solely by this roadmap.

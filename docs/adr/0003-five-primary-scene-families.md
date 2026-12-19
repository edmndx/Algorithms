# Support five primary scene families

Status: accepted, 2026-09-24. The user chose option A in the structure-support decision.

Version 2 supports Array, Matrix, Graph, Tree, and Linked List as primary scenes. Remove standalone Stack, Queue, and Hash Table support instead of preserving a separate non-catalog feature surface. The exact 20-entry catalog requires none of those dedicated scenes, editor structure selection currently comes from the catalog, and ADR 0002 removes the legacy import obligation.

Retain or extract auxiliary operation recognition genuinely needed by supported algorithms: BFS queue actions can change graph frontier state, recursive calls can change the active path, and map operations can supply narration. None creates another visualization pane or justifies keeping an otherwise unused standalone protocol, reducer, renderer, or instrumenter.

This intentionally contracts supported functionality rather than labeling all generic non-catalog code dead. Generic helpers used by the five families remain; dedicated obsolete paths and tests are removed or retargeted. Rejected alternative: keep eight families through new-format imports, with additional semantic/source contracts and verification outside the chosen scope.

D15 clarification, accepted 2026-09-24: retain operations with a supported ordinary-JavaScript instrumentation path, including structurally equivalent edited programs beyond the exact starters. Do not preserve additional graph/tree/list mutations solely as an import-only feature. Existing import-only capabilities were real support, but the version-2 break deliberately removes that extra surface. Imports still replay the retained vocabulary without executing or authenticating their embedded source. No implementation or Git-history rewrite is authorized by this ADR.

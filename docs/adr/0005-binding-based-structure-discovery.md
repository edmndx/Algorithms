# Discover primary structures through bindings, not prescribed names

Status: accepted, 2026-09-24. The user chose option A for primary structure naming.

Identify one primary structure through the selected scene family, lexical bindings, recognized input/allocation shape, and supported program uses. Consistent renaming of structures, parameters, and locals must preserve support. Reject absent or ambiguous candidates rather than choosing the first declaration or falling back to familiar names.

Mandatory names would simplify root selection but make ordinary behavior-preserving edits fail for visualization-specific reasons. Binding-based discovery costs bounded scope/data-flow analysis; it does not promise arbitrary JavaScript alias analysis. Unknown escapes, unsupported calls or mutations, and unresolved ownership remain fail-closed diagnostics. No source annotations, tracer calls, catalog IDs, or algorithm function names select semantics.

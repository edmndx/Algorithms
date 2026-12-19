# Replace version-1 traces without a legacy playback mode

Status: accepted, 2026-09-24. The user chose option A in the compatibility decision.

The refactor introduces trace version `2` and rejects version-1 imports with an actionable diagnostic. Existing exports contain visualization commands but lack the source-action facts and original document association needed for trustworthy narration and code synchronization; neither renaming commands nor grouping by source line can recover the missing execution.

Import/export remains in the existing UI for the new format. There is no automatic migration or visualization-only legacy mode: preserving that behavior would require an additional playback contract and an exception to the synchronized scene/narration/source invariant. Users can regenerate traces from original source that meets the new source contract; files without source cannot be faithfully upgraded. Rejected imports must not overwrite the editor or replace the accepted trace, and old files are never automatically modified.

The complete schema, embedded-source association, and retained scene families are separate decisions, now settled in ADRs 0003, 0004, and 0006 and the approved technical design. No implementation, commit, history rewrite, or push is authorized by this ADR.

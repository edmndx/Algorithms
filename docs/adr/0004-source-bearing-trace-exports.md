# Export the original source with the trace

Status: accepted, 2026-09-24. The user chose option A in the import source-association decision.

Version-2 exports include the exact original source text and primary structure so a trace is portable and its frames can use the existing Monaco playback decoration. On import, validate before accepting, reuse an exact matching source/structure tab or open an available existing-style tab slot, and select the bound document. If there is no match and no available slot, reject without overwriting code or replacing the accepted trace.

The alternative of exporting only a source fingerprint avoids embedding code but requires separately preserved source and makes a trace file insufficient on its own. We accept the larger, source-bearing file and the consequence that sharing it also shares its code. Store source once per trace, respect source limits, and preserve the original document rather than generated helpers or subsequent edits.

Import treats code as text and never executes it automatically. Use existing source-revision/stale-trace safeguards and one Monaco decoration owner; document association does not authenticate externally supplied execution facts. This does not authorize any implementation, commit, or history rewrite in the design session.

# Store one ordered sequence of source-action frame envelopes

Status: accepted, 2026-09-24. The user chose option A for D12 after separately confirming length-only LCS under D13.

Version-2 traces store initialization separately, then an ordered array of frames. Each frame owns its original-source span, semantic facts, and zero or more scene commands. Its position identifies the user-visible step; no independent flat command timeline, repeated frame UUIDs, or per-frame scene snapshots are required. Existing command reducers remain useful inside atomic frame reduction.

The rejected boundary-table design would retain a flat command stream but require validating two coordinated index systems and empty command spans. Frame envelopes directly represent meaningful scalar operations and returns that need narration without a scene mutation. Repeating an ID on commands alone cannot represent those empty frames without dummy commands.

Playback, Console selection, checkpoints, and Monaco source lookup all use the same frame position. Frame zero is the complete initialized scene; frames 1 through N are source actions. Commands cannot override their owning frame's source. Semantic variants, validation limits, and rendering rules are specified in the consolidated design approved on 2026-09-24. This decision does not authorize implementation or Git-history changes.

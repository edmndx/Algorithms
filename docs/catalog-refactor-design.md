# Catalog and playback refactor: approved implementation design

Status: approved on 2026-09-24. The user confirmed D1-D15 and the consolidated technical contract, including bounded source patterns, the 16 MiB trace budget, and Playwright/Chromium verification. The documentation session is complete. No implementation is authorized in this session.

Canonical language and fixed requirements live in [CONTEXT.md](../CONTEXT.md). This document records implementation evidence, trade-offs, and the design. The older 21-starter visualization plan is not authoritative. Accepted decisions govern product scope; the approved Technical Contract and consolidated starter tables resolve earlier alternatives and engineering notes. Those earlier notes record reasoning, not competing implementation options.

## Baseline and inspection

Inspected 2026-09-24:

- Branch: `main`, initially clean.
- HEAD and live remote `refs/heads/main`: `7b0d3bf81a44e9506422bb54733ad56b6a782e3e`.
- HEAD tree: `54b179d8c3170e6c1b5ef4368c472c5fc7c03cf7`.
- Reachable commit count: 30. Chronological ownership is recorded below.
- Catalog: 21 entries, eight structure families; there is no exact-20 constraint today.
- No pre-existing CONTEXT or ADR files were found in the repository file inventory.
- Read-only, in-memory Vite audit: all 21 current starters instrument, execute successfully, and pass `buildTimeline`, including semantic validation and reduction. This does not verify their returned algorithm results, educational completeness, or browser behavior.
- No new test or probe file was created. No full quality gate or browser verification is claimed for this documentation session.

### Current pipeline

```text
catalog/editor source + selected structure
  -> source contract -> structure-specific AST matcher -> generated source
  -> worker runner -> typed tracer -> flat command array
  -> validation -> command-index checkpoints -> playback command index
       -> scene reducer -> D3
       -> command-name console entries
       -> selected command.source -> existing Monaco decoration
```

| Concern                          | Current implementation and consequence                                                                                                                                                                                                                                                                                                                        |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Catalog and source selection     | `src/data/catalog/{algorithms.json,types.ts,index.ts}` and `src/features/codeEditor.ts`. Catalog declares structure; no algorithm ID is needed by the instrumentation dispatcher.                                                                                                                                                                             |
| Source contract                  | `src/instrumentation/sourceContract.ts`: mandatory canonical first primary declaration, restricted initializer, one safe direct invocation binding. Generic recursive array/matrix use is not supported merely because ordinary non-recursive invocation is.                                                                                                  |
| AST and edits                    | `ast.ts` parses Acorn locations; `sourceLine()` uses only the original starting line. `edits.ts` edits original offsets in reverse order and rejects overlap. Generated line offsets must not become Monaco locations.                                                                                                                                        |
| Array instrumentation            | `instrumentArray.ts` recognizes supported swaps, writes, and narrow `if` comparisons. A scalar comparison emits focus, comparison, and mark separately before the condition. Scalar boundaries, sums, returns, recursive ranges, and temporary-buffer merge writes are not automatically covered.                                                             |
| Matrix instrumentation           | `matrix/instrumentMatrix.ts` recognizes reads into an output collection, comparisons, swaps, and writes. Requires a literal initial matrix; emits a region after create. It does not establish DP dependencies, recursive flood fill, or backtracking semantics.                                                                                              |
| Graph instrumentation            | `graph/analyzeGraph.ts` selects BFS/Kahn structural recognizers. BFS requires an exact statement shape including `console.log(current)`; Kahn recognizes indegree arithmetic but emits only node/edge visits. `staticGraph.ts` accepts string adjacency lists, not weighted adjacency records.                                                                |
| Tree instrumentation             | `tree/analyzeTree.ts` recognizes traversal, depth, bounds, and level-order forms. Recursive traversal requires a console visit and emits only visit, not descent/return. LCA is not currently recognized.                                                                                                                                                     |
| Linked-list instrumentation      | `linkedList/instrumentLinkedList.ts` dispatches structural reversal/merge/read-only analyses. Read-only pointer movement emits anonymous visits. A top-level cycle-link assignment is a playback operation after create, not part of the initialized cyclic structure.                                                                                        |
| Stack/queue/hash instrumentation | `instrumentStack.ts`, `queue/instrumentQueue.ts`, `instrumentHashTable.ts` wrap recognized operations. These contain reusable once-evaluated argument helpers, but own dedicated primary scenes. They are not a complete semantic-event solution for auxiliary algorithm storage.                                                                             |
| Runner and session               | `runner/runner.ts` executes generated source in a strict async wrapper, silences user console, and returns commands/errors, not the algorithm result. `useTraceSession.ts` guards generated traces by source revision; imported traces have no bound original document.                                                                                       |
| Protocol                         | `protocol/traceSchemas.ts`: version 1, strict discriminated command union, optional source, 50,000-command cap. Trace values are finite numbers or strings; narration outcomes and unreachable distances need appropriate value representations.                                                                                                              |
| Semantic validation gaps         | Shared `input.focus`, `input.set`, `metrics.set` are exempted by `semantic/semanticIssues.ts`, not validated against context there. Array/matrix additions have partial validators; newer graph frontier/metric, tree frontier, list pointer/comparison, and hash probe cases lack their own validator branches. Do not carry these gaps into a new protocol. |
| Scene                            | `scene/sceneReducer.ts` and `scene/reducers/*` own immutable state. Clearing is command-dependent today, not a uniform frame boundary. Several stored fields have no visual consumer.                                                                                                                                                                         |
| Playback                         | `playback/timeline.ts` hides exactly two initialization commands and counts every later command as a step. Checkpoints are every 100 commands plus the end. `playbackReducer.ts` and `usePlayback.ts` expose no seek/speed action; delay is fixed at 750 ms.                                                                                                  |
| Console                          | `features/traceConsole.ts` humanizes command names (stack comparison becomes Peek). `MainPage.tsx` includes executed commands only, newest first. `ConsolePanel.tsx` has no frame/source link or selection action.                                                                                                                                            |
| Source highlighting              | `CodeEditorPanel.tsx` uses one Monaco decoration collection, clears null/out-of-range locations, and highlights an entire original line. MainPage suppresses source highlighting for imports and stale traces. Preserve this ownership.                                                                                                                       |
| Animation                        | `D3Scene.tsx` knows same-trace adjacent-forward movement, but SceneRenderer passes playback position only to Stack/Queue. Other renderers transition on ordinary updates, including reverse reconstruction. CSS transitions also need a seek-safe policy, not just D3 interruption.                                                                           |
| Identity                         | Array joins use stable `itemIds`, not values or indices. Swap reducer exchanges IDs with values; ordinary set retains the destination ID. This already solves basic swap identity; merge-buffer value provenance is a separate question.                                                                                                                      |
| Layout                           | Graph layout is deterministic and tree uses hierarchy. Linked-list slots are recomputed by traversing current next links from head, so rewiring can reposition nodes despite keyed joins.                                                                                                                                                                     |
| Visual channels                  | Existing mark/compare styles share the same red appearance for array/matrix; graph has processed-green and marked-red nodes, visited-blue and marked-red edges. Existing marker/distance text slots exist, but new descriptive scene text is prohibited. Roles that share a style cannot be assumed visually distinguishable.                                 |
| Incomplete rendering             | Array focus/value comparison, matrix visited/region/lines, graph frontier/current/metrics, tree frontier/current, and list pointers/comparison are not all consumed by their renderers. `renderContext.ts` draws range/pointer/grid/metric text, not a complete auxiliary structure.                                                                          |
| Imports                          | `features/trace/traceSerialization.ts` imports/exports strict version-1 command envelopes. Imports are a real reachable route to all eight scene renderers, even without catalog entries. Removing unused catalog families is therefore an API/support decision, not just dead-file deletion.                                                                 |
| Verification                     | Three Node test files cover Stack comparison, playback source locations/staleness, and Tree semantics. Some assert old catalog IDs or raw Peek narration; they must be replaced or retargeted later. There is no current browser-test script/dependency.                                                                                                      |

### External reference boundary

The [Algorithm Visualizer JavaScript library example](https://github.com/algorithm-visualizer/tracers.js) initializes data, explicitly selects/deselects elements, writes to a log tracer, and places delays. This supports the requested interaction philosophy, but it does not solve this project's automatic inference from ordinary JavaScript. Its separate tracer layout and explicit tracer calls are not proposed for adoption. The live site's JavaScript-only response was not a browser behavior audit.

## Decision frontier

Work one substantive question at a time. Repository facts are not questions for the user.

```text
D1 accepted: one meaningful source action per frame
  -> frame representation and command ownership
  -> narration facts/formatting ownership and zero-mutation events
  -> original source attribution, recursion, short-circuiting, atomicity
  -> frame-boundary transient clearing and checkpoint reconstruction

D2 accepted: new trace version, no version-1 compatibility
  -> new serialization and original-document provenance
D3 accepted: five primary scene families; no standalone Stack/Queue/Hash Table
  -> auxiliary semantics reuse -> dead-code inventory
D4 accepted: concise role labels in existing label slots, no explanatory text
  -> visual role mapping and simultaneous-state precedence
D5 accepted: use the existing step counter to cycle speed
  -> accessible seek/speed behavior and browser interaction checks
D6 accepted: current-frame narration plus history, newest first
  -> entry ordering, active frame, reset and seek behavior
D7 accepted: embed original source and safely bind an existing-style editor tab
  -> serialization payload, editor binding, staleness and safe import
D8 accepted: bounded primary DP-table allocation inside algorithm functions
  -> source contract, initialization boundary and supported allocation grammar
D9 accepted: deterministic first-solution search for both backtracking starters
  -> result contracts, termination, final scene, and fixture sizing
D10 accepted: binding-based discovery and consistent renaming
  -> editable-source contract, candidate ambiguity, and rename invariance
D11 accepted: linear-scan Dijkstra starter
  -> minimum extraction, ordinary-JavaScript helper scope, and narrated operations
D12 accepted: ordered source-action frame envelopes
  -> serialization, narration-only frames, reduction, and checkpoint validation
D13 accepted: LCS length only, without subsequence reconstruction
  -> LCS numeric result and completed DP matrix
D14 accepted: user console calls remain silent
  -> generated narration plus diagnostics, without a runtime-output stream
D15 accepted: source-supported operations only, including supported edited programs
  -> no additional import-only mutation surface; prune unowned APIs

Other product boundaries:
  unchanged appearance -> available role channels -> algorithm projections
  initialization/source subset -> recursion/DP/list setup contracts
  result/variant contracts -> all-20 fixtures and correctness oracles
  console/navigation behavior -> seek/speed accessibility without layout changes

Resolved branches -> ADRs where warranted -> final history allocation
  -> sequenced implementation and verification -> user design confirmation
```

### D1: source action versus multi-statement algorithm action (accepted: A)

The user selected A. [ADR 0001](adr/0001-source-action-playback-frames.md) records the decision and its scope. This fixes behavioral granularity, not the wire format or all instrumentation rules.

Current array scalar comparisons demonstrate the useful grouping case: one original condition emits three visual commands. Making these one frame does not lose source attribution. Grouping a complete Dijkstra relaxation is different: comparison, distance assignment, predecessor assignment, and frontier update can be separate source statements.

Accepted option A: one observed source action per frame. Several visual commands may explain that action, but a later assignment does not appear in an earlier comparison frame. Multiple distinct operations on one physical line can still have separate frames. A call/return has distinct boundaries rather than swallowing nested recursive events. This preserves causality with the existing single-line decoration.

Rejected option B: group several source statements into one conceptual algorithm action. This gives fewer steps, but requires a declared primary source location plus subordinate events, or an explicit relaxation of the single-event/single-location invariant. Simply assigning the last command's line hides earlier statements and is not sufficient.

Frame schema must follow this behavioral decision, not lead it. Candidate representations to compare afterward: a boundary table over contiguous commands; a frame envelope with semantic facts and command mutations; repeated frame IDs on commands. Test each against narration-only events, initialization, nested recursion, failed operations, import validation, and bounded reconstruction. Avoid retaining two independently authoritative event orders.

### D2: existing version-1 trace imports (accepted: A)

The user selected A. [ADR 0002](adr/0002-replace-version-1-trace-format.md) records the clean break. The new version is `2`; the runtime schema, payload, and source-document handling are defined by the approved Technical Contract and subsequent ADRs.

Re-read `features/trace/traceSerialization.ts`, `protocol/protocolVersion.ts`, `features/traceConsole.ts`, and the timeline/session source paths after D1. Current export is `{ version: '1', commands }`; command source metadata is optional, and the file does not bind the original Monaco document or record semantic narration facts. The current console derives labels from command types. Grouping commands by repeated source line cannot recover evaluated conditions, scalar updates, source-action boundaries, or recursion instances.

Accepted option A: introduce a new trace version for the new contract and reject version-1 imports with an actionable diagnostic. Users with the original supported source can regenerate a trace; a source-less old export cannot be upgraded faithfully. Keep the existing import/export UI and decide the new format's source provenance separately. This avoids a second legacy playback/narration contract but deliberately breaks old-file compatibility.

Rejected option B: retain version-1 imports as an explicitly limited visualization-only compatibility path. They cannot promise generated program narration or synchronized original-code highlighting. This would preserve old files at the cost of extra validation/playback behavior and an explicit exception to the requested three-way invariant.

This is solely a compatibility decision. Rejecting old files does not by itself authorize removing Stack/Queue/Hash Table from the new format; retaining a legacy import path does not necessarily require continuing automatic instrumentation for those scene families.

Implementation acceptance for D2: reject a recognized version-1 envelope before loading playback, display a concise diagnostic in the existing error channel, and leave the current accepted trace/editor document intact. Reject unknown versions rather than interpreting them as version 2. Export version 2 only. Verify valid new-format round trips, malformed/unsupported-version failures, and absence of legacy command-name narration. Old files are not deleted or rewritten. Regeneration requires source that satisfies the new source contract; source for retired algorithms is not automatically supported.

### D3: dedicated Stack, Queue, and Hash Table scenes (accepted: A)

The user selected A. [ADR 0003](adr/0003-five-primary-scene-families.md) records the support contraction. This settles primary-scene scope, not the full retained command vocabulary.

All 20 requested catalog projections use Array, Matrix, Graph, Tree, or Linked List (LIS remains provisionally Array). An internal BFS queue, DFS call stack, or Dijkstra distance map does not require a separate scene family.

Re-read `ui/MainPage.tsx`, `ui/components/useEditorTabs.ts`, `features/codeEditor.ts`, and `instrumentation/instrumentationTypes.ts`: current structure selection comes from the catalog, and new tabs inherit the active source's structure. Imports can load a different scene but do not currently change the editor's structure binding. There is no independent structure picker. Consequently, the new catalog supplies no standalone Stack/Queue/Hash Table editing entry point; D2 also removes the old-file route. New-format import support could deliberately retain those scenes, but it is not required by the new catalog.

Accepted option A: support five primary scene families in version 2 and remove standalone Stack/Queue/Hash Table protocol, scene, renderer, and instrumenter paths that then have no runtime consumer. Retain or extract auxiliary queue/stack/map operation recognition only where it genuinely supports the 20 algorithms, their narration, or their primary-scene state. This is a product scope contraction, not a claim that current generic support was never useful.

Rejected option B: retain all eight dedicated scene families as a supported non-catalog feature through version-2 imports. This would require extra semantic/source contracts, validation, reconstruction, and browser verification outside the requested catalog scope. Dedicated source instrumenters would additionally need a defined usable entry point.

Neither option permits adding a queue pane to BFS or a stack pane to DFS. The catalog remains exactly 20. Do not remove generic helpers used by retained families simply because their original module was named after a retired scene.

#### D3 removal and reuse boundary

Remove the three standalone variants from the source-contract/structure enums, dispatcher, protocol schemas/types/validators, tracer scene APIs, scene state/reducer branches, SceneRenderer dispatch, dedicated renderers, limits, and exclusively used CSS. Retire `instrumentStack.ts`, `queue/instrumentQueue.ts`, `instrumentHashTable.ts`, the three corresponding scene reducers/validators, and `renderStack.ts`, `renderQueue.ts`, `renderHashTable.ts` after extracting only demonstrably needed behavior. Prune their barrel exports, fixtures, and dedicated tests; retarget relevant evaluation-once/short-circuit/animation regression coverage to live paths rather than preserving obsolete APIs just for tests.

Do not retain a Stack-named comparison type alias solely for version-1 compatibility. A structure-neutral comparison vocabulary may remain where Array, Linked List, or semantic events need it. Queue enqueue/dequeue facts may update Graph frontier and narration without invoking a queue-scene command. Recursive path state belongs to the current primary scene and trace, not a rendered Stack. JavaScript Map usage can be narrated without simulating arbitrary hash buckets.

Acceptance: version-2 source/import dispatch admits exactly the five supported families; a standalone stack/queue/hash-table scene is rejected. Auxiliary operations still preserve JavaScript behavior and narrate correctly. Generic helpers remain only with a concrete retained caller or accepted input path. Do not reject or delete ordinary JavaScript variables named queue, stack, or map merely because the corresponding standalone scenes are retired.

History implications are now fixed for the affected slots: slot 21 owns Matrix rendering and can be reworded `feat(visualization): render matrix scenes`; slot 22 owns Linked List rendering and can be reworded `feat(visualization): render linked list scenes`; slot 27 owns generalized forward-adjacent/seek-safe animation and can be reworded `fix(visualization): make playback animations seek-safe`. Each retains meaningful work, so no empty commit is necessary. The history ownership and message-update sections define the final allocation; implementation patches are not produced in this session.

### D4: scene role labels versus explanatory text (accepted: A)

The user selected A. This clarifies the existing no-redesign constraint and is recorded directly in CONTEXT; it does not require a separate ADR.

The brief forbids additional descriptive scene text while also requiring named pointers and accurately distinguishable semantic roles. Current `renderArray.ts`, `renderMatrix.ts`, `renderLinkedList.ts`, and `renderGraph.ts` already create small `visualization-marker` text slots. Graph also has a separate existing distance label slot. Current array and matrix marked/compared CSS produces the same red emphasis, so class names alone do not make these roles visually distinguishable.

Accepted option A: permit concise role/data labels only in existing label slots, with unchanged position, typography, colors, and geometry. Examples are `L`, `M`, `R`, `slow`, `fast`, `top`, `left`, `diag`, or a graph distance in its existing distance slot. These identify the highlighted data; explanations, arithmetic, summaries, and scalar counters stay in Console. No free-floating `input: 0`, metrics block, descriptive sentence, new legend, or extra panel is allowed. Labels must be bounded and handled without resizing the scene elements; exact role vocabulary and collision cases remain to be designed.

Rejected option B: do not introduce role labels, using existing emphasis plus Console to identify their meaning. This would keep the scene text stricter but could not independently distinguish two identically emphasized slow/fast targets or multiple DP dependency roles at the same paused frame with today's styles. Invisible DOM attributes are not a visual solution.

This decision does not authorize new styles or per-algorithm renderers. The projection map below defines precedence and role mappings; browser checks must verify co-located pointers and readable dependency labels. Multiple labels on the same element must retain all required role identities, in deterministic order, without new label rows or geometry changes. Do not solve overflow by silently hiding one pointer; the bounded vocabulary must fit the existing slots for supported starters.

Implementation acceptance for D4: reuse the existing marker/distance slots and visual tokens; verify labels and computed styles at single-role and co-located-role checkpoints. Remove the free-floating `renderContext.ts` output path if it has no remaining allowed consumer; do not replace it with scalar chips or another textual overlay. Ordinary element values and existing indices remain. Detailed arithmetic and counts are narrated, not made into a second visualization.

### D5: playback-speed interaction without a new visible control (accepted: A)

The user selected A: reuse the current/total counter, with unchanged visible appearance. Record this behavioral rule in CONTEXT; no separate ADR is needed.

Re-read `ui/components/PlaybackControls.tsx`, `playback/usePlayback.ts`, `ui/components/VisualizationPanel.tsx`, and the playback CSS. The strip contains Reset, Previous, Play/Pause, Next, a read-only progress bar, and a current/total counter. The hook has a fixed 750 ms delay and no speed or seek API. The visualization panel is already keyboard-focusable, with expanded-mode Escape/Tab handling that must be preserved.

Seeking reuses the existing progress track with pointer and keyboard interaction, plus the required Console-entry activation. Keep its appearance; give it proper interactive semantics and an accessible focus indication using existing focus tokens. No extra slider panel or displayed controls are needed. Manual seeking pauses playback, consistent with the current Next/Previous behavior.

The alternatives considered were:

- Accepted option A: make the existing current/total counter a button that cycles playback speed while preserving its displayed counter text, dimensions, typography, and normal appearance. Mouse/touch activation and Enter/Space use the same action. Its accessible name and native title disclose the current speed and action; no new visible speed badge or custom tooltip is added. This provides pointer access but gives the counter a secondary function that needs clear accessible labeling.
- Rejected option B: leave the counter noninteractive and use keyboard shortcuts scoped to the visualization area to change speed. This would avoid reusing the counter, but has poorer discoverability and no pointer-only/touch-only speed interaction.

Control interactions never add source-action frames or change algorithm state. The multiplier affects scheduling only. No controls are being changed in this session.

Approved implementation defaults:

- Default 1x; each activation cycles `1x -> 2x -> 0.5x -> 1x`. Use the current 750 ms base delay divided by the multiplier: 750, 375, or 1500 ms. Three fixed choices suffice; no speed-settings subsystem or persistence storage.
- Keep speed for the current app session across pause, manual steps, reset, trace replacement, and catalog selection. A page reload returns to 1x. Reset resets algorithm playback, not the user's speed preference.
- Changing speed keeps the current frame and playing/paused status. Cancel the outstanding playback timer and, if playing, schedule one fresh delay at the new rate. Never catch up by skipping frames or dispatch an extra tick immediately.
- Existing 200 ms D3 transitions and 300 ms CSS transitions fit within the fastest 375 ms interval. Keep those durations for ordinary adjacent-forward playback; backward/random seek still needs immediate projection and transition suppression independent of speed.
- Use a native button for the counter, resetting button presentation to match existing counter styling and reusing the existing focus treatment. Its accessible name includes speed/action; preserve the current/total content for assistive technology. Do not introduce global keyboard shortcuts or intercept Monaco input.
- The existing track becomes an accessible frame slider with bounds `0..N`: pointer position selects the nearest clamped frame, keyboard arrows move one frame, Home/End select the endpoints. Start of manual seek pauses; release stays paused. Console activation uses the same seek action. Pointer seek to an adjacent frame is still a seek and must not trigger a forward-step animation solely because its numeric delta is one.
- While paused, timer-free speed changes must not alter scene, narration, or source. Verify these invariants through both pointer and keyboard paths, including expanded-mode focus containment.

### D6: Console history and future entries (accepted: A)

The user selected A. Preserve the executed-prefix, newest-first behavior, replacing command labels with semantic narration. This is recorded in CONTEXT without a separate ADR.

Re-read `features/traceConsole.ts`, `ui/components/ConsolePanel.tsx`, `ui/MainPage.tsx`, and `playback/playbackReducer.ts`. Console currently renders the executed command prefix in reverse order, newest first. At step zero it has no operation entries. Next/Previous/Reset pause; Console rows currently have no navigation semantics.

Accepted option A: retain the executed-prefix, newest-first model with semantic narration. At frame N, display entries N through 1; the top entry is the active frame. Seeking backward removes later entries from the displayed prefix without deleting them from the trace; forward playback restores them. Reset shows no algorithm narration. Activating a past entry pauses and seeks to it; forward jumps use the existing track. This matches current behavior and avoids presenting future outcomes as already executed.

Rejected option B: show the complete narration transcript, including future entries, with the active frame identified. This would permit direct forward and backward navigation through Console, but requires explicit future/current/past presentation within unchanged styles and reveals results before playback reaches them.

Rows derive from immutable trace frames, not an append-only runtime log or renderer history. Seeking must not generate duplicate narration. User console output remains suppressed under D14; execution diagnostics remain distinct from generated narration. No additional console panel or layout change is included.

Implementation rules for D6:

- Each source-action frame supplies one educational entry; several visual commands in that frame do not multiply entries. A frame with no visual mutation can still have narration. Initialization is frame zero and produces no algorithm narration entry.
- Frame identity within the loaded trace, not displayed row position, keys a row and its seek target. Do not renumber surviving entries after a backward seek. Clear/rebind rows when the trace changes so an old row cannot seek in another trace.
- At a valid bound source document, mouse/keyboard activation seeks and pauses through the same controller action as the progress track, then the existing Monaco decoration reflects that frame's source. D7 defines imported-document binding; a row must never highlight an unrelated document.
- The active entry is the first row and exposes current-step semantics to assistive technology. Reuse existing focus treatment for keyboard activation; no new badge, palette, typography, or panel is required. Keep focus on the activated surviving row when it moves to the top.
- Reset empties narration and clears the playback decoration while retaining the initialized scene. Seeking from N to K displays K..1 immediately; replay displays those same immutable entries, without duplicates. Speed changes do not reorder or alter entries.
- Preserve manual browsing of older entries during playback rather than forcing scroll position on every tick. Explicit navigation can reveal its selected entry. Browser checks cover reading history, row activation, reset, and live-region behavior without replaying the entire transcript to assistive technology each step.

### D7: original source for imported traces (accepted: A)

The user selected A. [ADR 0004](adr/0004-source-bearing-trace-exports.md) records the serialized source and safe document-binding decision.

Re-read `features/trace/traceSerialization.ts`, `features/useTraceSession.ts`, `ui/MainPage.tsx`, and `ui/components/useEditorTabs.ts`. Current exports contain no source document; importing loads playback but does not replace/create an editor tab or bind a revision. MainPage intentionally disables the source decoration for imports. There are three available additional editor-tab slots, and new tabs inherit the active structure unless explicitly supplied.

Accepted option A: include the exact original source text and its structure in each version-2 export. On import, validate the complete trace first, then reuse an exact source/structure match or open and select the source in an available existing editor-tab slot. Preserve all existing tab contents; if no slot is available and no exact match exists, reject with an actionable close-a-tab diagnostic rather than overwriting a document. Imported code is displayed as text, never executed automatically. This makes exports portable and permits the same frame/source mechanism as generated traces, but exported files now include the user's code.

Rejected option B: export a source fingerprint instead of source text and require the corresponding exact source to be open in the editor before accepting an import. This would avoid embedding code and creating tabs, but makes a trace file insufficient by itself and requires users to preserve/share the source separately.

Line/span validation is against the associated original document, not generated helper code or the selected catalog starter. Edits invalidate that association using the existing stale-trace mechanism; filenames alone cannot establish a match. An imported trace remains untrusted data: document association is not proof that supplied events were genuinely produced by that source. Import performs validation, not execution or an attempt to recover missing semantic facts.

Implementation rules for D7:

- Store the original source once per trace, not per frame, using the existing 256,000-byte source limit. Preserve the actual text and line endings; never export generated instrumentation or the current edited document in place of the source bound to the trace. Do not add a redundant source fingerprint when exact text is available.
- Match code and structure exactly. Prefer the active matching tab, otherwise the first matching tab in displayed order; if none matches, use a free additional tab slot with the imported structure explicitly bound. Do not inherit an unrelated catalog structure or increase the existing three-additional-tab limit.
- Stage file/schema/semantic/source-span validation and verify tab availability before accepting playback. Recheck the import task identity and current tab availability at commit time. A stale task, invalid trace, or unavailable slot changes neither the editor contents nor the previously accepted timeline.
- Select the associated tab on successful import and initialize playback at frame zero. Reuse the existing Monaco decoration and source-revision mechanism. Renaming a tab does not alter its source identity; editing it must not silently remap old spans, and switching to an unrelated document cannot apply that trace's decoration.
- Import is data loading only: no worker run, dynamic execution, dependency loading, or automatic Run. A later explicit Run uses the normal source-contract/sandbox path. Embedded filenames, if retained, are display metadata, never local paths to open.
- Round-trip tests cover exact source, frame facts, and commands; browser checks cover matching-tab reuse, newly opened tab, full-tab rejection, edited-source staleness, wrong active tab, and concurrent import cancellation. Include an import fixture whose embedded JavaScript would have a side effect if executed and prove that import does not execute it.

### D8: location of primary DP-table allocation (accepted: A)

The user selected A. Record this supported-code and initialization rule in CONTEXT. It does not approve a general JavaScript interpreter or arbitrary allocation inference.

Re-read `instrumentation/sourceContract.ts` and `matrix/instrumentMatrix.ts`. Today the primary matrix must be a literal array of literal rows in the first meaningful top-level declaration. Initialization is injected immediately after that declaration. A normal function-local `Array.from` allocation is rejected, independently of whether its recurrence is otherwise recognizable.

Accepted option A: allow bounded, structurally recognized primary-table allocation inside a supported algorithm function. A conventional `lcs(first, second)` can allocate its own matrix; capture the complete allocated grid as frame zero before base-case writes and recurrence operations. This preserves ordinary function signatures, but requires explicit allocation and scope/binding support. It does not promise arbitrary allocator execution or generic inference of every temporary array as a scene.

Rejected option B: require setup code to allocate the complete primary table and pass it into the algorithm, such as `lcs(first, second, matrix)`. This would simplify initialization ownership, but introduces a visualization-oriented work-table argument into otherwise conventional algorithm signatures. Dimension-based allocation would still need a bounded supported grammar; forcing a hand-written literal DP grid is not a useful solution.

Both options initialize the fundamental grid before the first pedagogical algorithm frame and keep it in one Matrix scene. A table filled with allocation defaults is not yet a table of computed DP results; later base-case/recurrence writes must remain observable. Ordinary input matrices for Flood Fill and boards for N-Queens can still be supplied explicitly. Multiple primary allocations, row aliasing, unsupported side-effectful initializers, and ambiguous scene candidates must fail closed rather than choose a scene by function name or catalog ID.

Implementation consequences of accepted D8:

- Replace the first-top-level-literal restriction where it blocks supported function-local allocation. Identify the primary table by resolved binding and recognized uses, not by the spelling of the algorithm function or a catalog identity. Scope/binding resolution must distinguish temporary tables and shadowed declarations.
- Use the bounded allocation grammar defined in the Technical Contract: `Array.from({ length: rows }, () => Array(columns).fill(0))`, with unshadowed built-ins, fresh rows, bounded finite integer dimensions, and side-effect-free dimension expressions. This is the approved bounded grammar, not blanket support for all `Array.from` callbacks or arbitrary constructors.
- Capture actual initialized values once at the successful allocation boundary; do not re-evaluate operands to obtain visualization data. Reject aliased rows rather than presenting them as independent DP cells. Validate resource bounds before a recognized oversized allocation can consume memory, while preserving behavior for supported in-bound programs.
- For function-local table construction, argument binding and setup establish the playback baseline. The first educational frame follows complete allocation; do not emit a call/setup frame that would need a nonexistent primary scene. Calls and returns after that boundary retain D1 source-action behavior.
- Base-case assignments, including writes that store the same numeric value as an allocation default, remain real source actions. Their execution/known-cell state must not be inferred merely from seeing zeros in the initial grid.
- Default starters should avoid early returns before primary allocation when a complete initialized scene is required. The final edge-case contract must still specify empty inputs and invalid dimensions rather than silently dropping their traces.
- Cover nominal allocation, input-derived dimensions, empty-string DP dimensions, shadowed built-ins, row aliasing, unsupported side effects, multiple scene candidates, allocation limits, and source spans. A failure produces the existing diagnostic path, not a partially fabricated scene.

### D9: backtracking stopping rule (accepted: A)

The user selected A for both Sum of Subsets and N-Queens. Record the result contract in CONTEXT; no separate architectural ADR is required for this starter variant choice.

The current catalog contains neither Sum of Subsets nor N-Queens, so existing starter behavior cannot answer their result contract. Current execution has a 5,000 ms worker timeout (`sandbox/sandboxClient.ts`) and a 50,000-command limit (`protocol/traceSchemas.ts`). Version 2 also needs an independent frame bound because narration-only frames can contain no commands. Limits must not be raised merely to accommodate unbounded enumeration.

Accepted option A: both default backtracking starters stop at the first valid solution in a deterministic branch order, or return an explicit no-solution result after exhausting the search. Choose input fixtures that actually require failed branches and undo operations before success. Successful early return leaves the chosen subset/board visible because the program retains that solution; unsuccessful branches explicitly remove their choices.

Rejected option B: enumerate every valid solution. This would teach continued search after success but produces longer traces and requires solution-collection/copy semantics as well as a defined final working-state result after cleanup. No solution-enumeration mode is added to the catalog entries.

Planned default fixtures are a 4-by-4 N-Queens board with columns processed left-to-right and candidate rows ascending, and subset values `[3, 4, 5]` with target 9 using include-before-exclude depth-first search. Their expected first solutions are queen rows `[1, 3, 0, 2]` by column and subset `[4, 5]` at original indices `[1, 2]`. Both deliberately require failed branches and undo before success. Input domains and exact JavaScript return types will be pinned in the consolidated algorithm contracts.

Verification consequences: assert that no further search occurs after the first successful return; the terminal scene retains only that solution, not abandoned branches. For unsatisfiable cases (including N-Queens sizes 2 and 3), assert that exhaustive failure leaves no queens or subset selections. Include reverse/random seek immediately before and after each undo, and compare to sequential replay. Index identity, not value equality, tracks subset membership when input values repeat. Limit/timeout failure is an execution diagnostic, never a false no-solution result.

### D10: primary structure naming (accepted: A)

The user selected A. [ADR 0005](adr/0005-binding-based-structure-discovery.md) records binding-based discovery, consistent renaming, and rejection of ambiguous candidates.

Current `instrumentation/sourceContract.ts` explicitly prescribes `array`, `matrix`, `graph`, `tree`, or `linkedList` for each retained scene family and searches declarations by that spelling. The existing primary-operation bindings can follow a root into a directly called function's parameter, but do not remove the mandatory initial name. This is distinct from function-name or algorithm-ID matching, which the brief already forbids. D8 removes the first-top-level-literal restriction for internal DP allocation, but does not by itself settle the naming convention.

Accepted option A: permit consistent renaming of primary structures, parameters, and local bindings within the supported syntax. Identify the primary scene through the selected structure family, lexical bindings, recognized input/allocation shape, and supported operations/data flow. `numbers`, `board`, and `dp` can be ordinary names rather than hidden visualization API requirements. Reject zero or multiple valid primary candidates; do not select the first array or use variable-name heuristics as a fallback.

Rejected option B: retain documented mandatory primary names while allowing D8's new allocation location and grammar. This makes root selection explicit and simpler, but harmlessly renaming `matrix` to `dp` can prevent visualization even though JavaScript behavior is unchanged. Function names and other local bindings still cannot become algorithm-identity selectors.

The accepted contract remains fail-closed and bounded. It is not arbitrary alias analysis or support for any JavaScript program: unknown escapes, computed calls, unsupported mutations, ambiguous shadowing/ownership, and unrecognized patterns still produce diagnostics. Rename-invariance tests for approved patterns must preserve results and semantic operations while referring to the renamed original source. No annotation or tracer call is required in starter code.

### D11: Dijkstra minimum-selection method (accepted: A)

The user selected linear-scan minimum selection. This is a starter-variant decision, not a separate architectural ADR.

The current graph instrumenter recognizes narrow BFS/Kahn structures, not weighted shortest-path relaxation. No Dijkstra implementation or reusable heap/priority-queue helper exists in `src` or `tests`, and no installed dependency supplies one. Either variant requires weighted-graph recognition, successful-relaxation semantics, distance/frontier projection, and source-action narration; neither gets a separate queue scene.

Accepted option A: scan unsettled vertices to choose the smallest finite tentative distance. This keeps the ordinary JavaScript focused on minimum selection, settling, and relaxation without a second data-structure implementation. Its scalability ceiling must be explicit in the algorithm description; it is not presented as the priority-queue variant.

Rejected option B: use a binary min-heap implemented in readable ordinary JavaScript. This teaches priority-queue operations useful in larger sparse-graph problems, but adds helper source and supported structural patterns. A lazy-entry implementation would also need to explain stale-entry skips and distinguish queue entries from frontier node membership. No heap helper, heap-specific recognizer, or heap renderer is required by the selected starter.

The decision fixes pedagogical scope, not a claim that only one variant computes valid shortest paths. The selected starter must reject negative weights, settle only actual selected minima, preserve deterministic tie order, and leave unreachable distances explicitly represented. Frontier means finite-distance unsettled vertices, not a fabricated queue. Selecting the next minimum and marking it settled are separate source actions if the starter performs them separately; distance and predecessor updates occur only on a successful relaxation. Stop when no finite unsettled candidate remains.

Approved consolidation defaults: use graph declaration order to resolve equal tentative distances; replace a predecessor only on a strict improvement, so equal-cost alternatives retain the first discovered predecessor. Tests must cover a vertex whose distance improves after initial discovery, tied minima, zero-weight edges, and an unreachable vertex. Narration describes scanning/selecting rather than enqueueing/dequeueing operations that the program does not perform.

### D12: frame representation (accepted: A)

Current `features/trace/traceSerialization.ts` exports one flat command array, and `features/traceConsole.ts` derives every entry from a command type. D1 requires source-action steps; D2 permits changing the wire format. The user selected frame envelopes; [ADR 0006](adr/0006-frame-envelope-traces.md) records ownership of frame boundaries and facts. This does not permit narration to expose command names.

- Repeating a frame ID on each command is insufficient by itself: a failed comparison, scalar-only calculation, or recursive null return can need narration without a scene mutation. Adding dummy mutations to host those events is not acceptable.
- A boundary table over a flat command stream can retain current command reduction, but needs rules for empty spans, contiguous complete coverage, frame metadata, and agreement between two collections.
- A frame envelope containing source-action facts and zero or more commands represents these cases directly. The command reducer can still be reused internally; an empty command list is a legitimate narration-only frame. Initialization remains separate from algorithmic steps and no full scene snapshots are stored per frame.

Accepted option A: store an ordered array of frame envelopes, each with original source, semantic facts, and its commands. This keeps ownership local and makes narration-only frames ordinary, while requiring transport/tracer/timeline consumers to adopt the new envelope.

Rejected option B: retain a flat command array and add ordered frame metadata with command start/end offsets. This changes fewer command-stream consumers initially, but requires validating complete nonoverlapping coverage, empty spans, and consistency between frame and command indexes. Both can reuse the current command reducer; retaining a flat top-level array is not necessary for reuse.

The frame-envelope representation, semantic variants, initialization contract, source provenance, and bounded validation are accepted as defined in the Technical Contract. D2 removes the need to retain the version-1 wire shape. Array position identifies a frame within a trace; do not add UUIDs or a separate event bus without a concrete need.

Approved technical contract: one version-2 envelope contains original source/structure, initialization commands, and one ordered array of frames. Each frame carries one original-source span, one discriminated semantic operation with runtime facts, and zero or more scene commands. Frame position is its identity within the accepted trace. Commands inherit their frame's source ownership; do not retain independently conflicting command locations. Frame zero reduces initialization, has no algorithm narration, and clears Monaco's playback decoration. Initialization cannot contain later algorithm writes disguised as setup.

Generated instrumentation captures semantic facts at execution time from already evaluated operands/results; it does not generate narration by guessing from command names. A pure formatter turns those facts into one Console entry per frame. Scene commands and facts originate at the same observed action; playback neither recomputes algorithm decisions nor derives a second semantic timeline from reconstructed scenes. Scalar-only events and null returns can therefore narrate without fake scene mutations. Semantic operation schemas must be bounded discriminated unions, not arbitrary free-form narration strings or a generic event-provider framework.

Frame reduction clears frame-owned transient emphasis, applies its commands in order, and exposes only the completed frame to the UI. Persistent values, selections, frontier membership, pointers, and active ranges survive unless changed by that action. Checkpoints occur only at complete frame boundaries and reuse immutable scene reconstruction. Limit both frames and total commands so narration-only traces cannot bypass bounds. Validate source spans against the embedded original document; the existing Monaco decoration still shows the frame's start line. ADR 0006 fixes envelope ownership; the Technical Contract below supplies the semantic vocabulary, lifetime rules, and validation budget for implementation.

#### Concrete envelope and timeline rules

The structural contract is `{ version: '2', source: { text, structure }, initialization, frames }`. Initialization contains one scene initialization and primary-structure creation payload, including full initial graph/list connectivity. Each `frames[i]` contains `{ source, operation, commands }`: an original-document span, discriminated semantic facts, and ordered commands with no independent source ownership. No redundant narration string, timestamp, UUID, flattened command copy, or scene snapshot is serialized.

Position 0 reduces initialization. Position N greater than zero represents `frames[N - 1]`; its Console row and source decoration use that same entry. Validate the entire trace before replacing the accepted session. A local accepted-trace identity distinguishes renderer sessions without a wire-level UUID. Total steps equal `frames.length`, including empty-command frames.

Reuse the current checkpoint interval of 100, measured in complete frames rather than commands, plus initialization and final checkpoints. Use the same transient-clear plus command-reduction path for sequential execution, checkpoint construction, and seeking. No intermediate command boundary is selectable.

Retain the existing 50,000 total-command ceiling across initialization and all frames. Enforce a separate 50,000-frame ceiling so narration-only traces remain bounded. Preserve current source and collection limits. Large facts such as returned collections are bounded by the Technical Contract, including its 16 MiB aggregate serialized-byte budget.

Validate each whole frame before appending it; failed operations cannot append partially successful frames. Unknown variants, retired structures, illegal targets, malformed spans, or invalid initialization reject the trace. Stateful validation checks commands against prior state and cross-checks operation targets/results where deterministically available. Never execute embedded source to validate imports or treat imported facts as authenticated execution.

### Narration ownership within source-action frames

Repository evidence: `runner/runner.ts` supplies a silent console and returns captured commands, while `features/traceConsole.ts` turns command type names into labels. Neither supplies the evaluated scalar operands, failed checks, or return values required by the brief. Extending those labels cannot recover facts that were never recorded.

- Instrumentation recognizes supported operations and captures runtime operands/results once, alongside the responsible original AST source. It records facts, not sentences or guessed future actions. Tracer emission validates and bounds those facts; it does not independently execute comparisons or recurrences to discover their outcome.
- Console uses one pure formatter over discriminated semantic facts. It formats comparisons, assignments, worklist operations, calls/returns, and solution choices in program terms. Roles come from resolved bindings and structural recognition, not catalog IDs, function names, or renderer classes. Keep this responsibility in the existing trace-console feature rather than adding an event bus or narration-provider registry.
- Playback selects the recorded operation; it neither reruns source nor recovers narration from the rendered scene. The same frame owns the scene effects, narration, and source. Exactly one Console entry represents that frame, though its sentence may explain several effects of the same source action.
- Serializable facts distinguish numbers, booleans, null, unreachable distance, and node identity without conflating a node with its displayed value. Old/new values refer to the observed operation. Imported text is rendered as text, never HTML or executable templates. Unknown operation variants are rejected, not displayed as raw names.
- A successful comparison cannot narrate a subsequent assignment before that assignment executes. A short-circuited operand cannot be narrated as checked. Return/solution messages report actual returned values; they do not infer success merely because playback reached its final frame.
- Preserve the current silent handling of arbitrary `console.log`/`warn`/`error` calls as the minimal default; their arguments still evaluate normally. Do not add a runtime-output capture feature under the guise of semantic narration. Existing run diagnostics remain visibly distinct from frame history and cannot seek to an invented source action. If displaying user logs later becomes a requirement, it needs its own bounded ordering contract.

This approved ownership model uses the D12 envelopes and the fact union and validation rules in the Technical Contract; the architectural owner is supported by execution evidence, not a preference for additional layers.

### D14: arbitrary user console output (accepted: A)

Current `runner/runner.ts` passes a frozen silent implementation of `log`, `warn`, and `error` to both traced and untraced execution. Arguments execute, but output is not captured. `ConsolePanel.tsx` renders supplied log/error rows; it is not a general JavaScript console. The brief requires generated narration to be separate from arbitrary user output but does not explicitly require displaying the latter.

Accepted option A: retain silent user console calls and show generated program narration plus existing execution diagnostics. No additional output protocol or ordering behavior is needed. Logging arguments still execute normally; starters never require logging to produce narration.

Rejected option B: capture user output as separately identified rows in the existing Console. This would preserve layout but add bounded value serialization, source attribution, ordering relative to frames, seek visibility rules, and tests preventing confusion with generated narration.

The user selected A. Keep the existing silent console boundary; do not add a runtime-output stream or turn logging calls into narration triggers. Test that logging arguments still evaluate once, thrown argument errors still propagate, and repeated play/seek does not generate runtime output. Execution diagnostics remain separate from frame history. No separate architectural ADR is needed for preserving this existing product boundary.

### D15: import-only mutation capabilities (accepted: A)

The existing protocol supports graph node/edge insertion and deletion, tree root/child/value changes, and linked-list rewiring. Those are real version-1 import capabilities, not imaginary dead branches. However, the new catalog uses fixed Graph/Tree/List topology after initialization; Floyd moves references rather than rewiring links. D2 rejects old imports, and D12 requires new frames to include source and semantic facts. D3's five-family decision does not settle whether every generic operation within those families must survive the format break.

Accepted option A: version 2 supports operations with a concrete supported ordinary-JavaScript instrumentation path, including structurally equivalent edited programs beyond the 20 exact starters. Retain and test generic helpers used by those paths, but do not maintain extra mutations solely for hand-authored imports. Source-bearing imports may replay supported operations; they do not promise that embedded source is authentic or automatically instrumentable.

Rejected option B: additionally retain generic graph/tree/list mutation operations as an intentionally supported import-only feature. This would be a legitimate runtime path, but each operation would need version-2 semantic facts, validation, reduction, rendering, and tests despite having no supported ordinary-source emitter.

The user selected A. This narrows the supported source/trace surface, not matching to catalog IDs or exact starter text. Remove additional import-only APIs; keep array writes, matrix writes, swaps, pointers, and other operations exercised by supported source. [ADR 0003](adr/0003-five-primary-scene-families.md) now includes this boundary clarification rather than introducing a duplicate support-policy ADR.

### Source-action and lifetime rules independent of storage details

These rules consolidate the brief and accepted source-action granularity. D12 selects frame envelopes, but neither decision authorizes implementation. The concrete representation rules below are approved.

#### Original source and execution boundaries

Repository evidence: `instrumentation/ast.ts` parses with Acorn locations enabled. The current timeline looks up the selected command's source and returns null at initialization. `CodeEditorPanel.tsx` owns one decoration collection and highlights a whole original line. Preserve that ownership; generated code offsets are never a source map.

1. Capture locations from the unmodified parsed document before injection. Use the exact responsible expression, assignment, call, or return node, not a containing loop merely because it is easier to find. Source-span convention: one-based lines and UTF-16 columns, end exclusive; Acorn's zero-based columns become one-based without changing the original text. Preserve CRLF and Unicode in the embedded document. Do not fabricate columns when unavailable.
2. Every educational frame requires a valid original-source span. Initialization has none and clears the decoration. Diagnostics are not synthetic algorithm frames. Import validates spans against the embedded text before acceptance; source association does not prove an external trace's execution claims are authentic.
3. A completed comparison frame records actual once-evaluated operands and outcome, before a later branch assignment. A write frame shows the post-assignment value only after the write succeeds. A failed comparison can focus operands but cannot mutate the compared value. A same-value assignment remains a real write.
4. Dependencies within one assignment may be captured as facts for that assignment's frame: the frame shows the resulting destination and the dependencies actually read. It must not claim that a separate read step or separate `Math.min` statement occurred. Distinct recognized comparisons and subsequent assignments remain separate frames. No duplicate generic statement narration is added around an already narrated action.
5. For `&&`, `||`, and conditional expressions, record only executed operands/branches in JavaScript order. An unevaluated right operand gets neither narration nor highlighting. Recognized comparisons can have individual frames even on one line; plain Boolean plumbing need not add redundant frames. Unsupported effects fail closed rather than being evaluated again to obtain trace data.
6. A supported recursive call records entry after its arguments have been evaluated and before its body runs. Nested body frames follow in execution order; the call does not contain them as mutations. A return records the evaluated return value and original return location, unwinds the call path, and precedes any caller assignment that consumes it. Null/base-case returns remain narratable. Top-level setup before primary allocation stays outside algorithm frames under D8.
7. For `result = recurse(child)`, call, child-body, return, and caller assignment retain their causal order and distinct responsible AST nodes. Repeated calls at the same source location remain distinct frame positions. No source-line grouping or function-name dispatch is allowed.
8. Multiline operations highlight the start line of their responsible AST span using the existing whole-line decoration. Keep the full span for validation and tests; do not add a second range-highlighting system. Moving a condition onto another original line must move its frame's location accordingly.
9. Several source statements that form one conceptual relaxation, merge, or backtracking action are not merged. Several visual effects of one source action can be applied together. This is the boundary between logical frames and internal commands, regardless of D12.
10. Generated helpers preserve operand count, argument order, short-circuiting, returned values, and thrown exceptions for supported syntax. A failed operation never emits a successful completion frame. Preserve the existing run-failure diagnostic/trace-acceptance boundary; do not silently publish a successful-looking partial run or fabricate unwind operations after a timeout.

#### Persistent and transient state

Clear frame-local emphasis once at each frame boundary, then apply all effects of that frame. Do not clear between internal commands. Narration-only frames still clear prior transient emphasis. Pausing or changing speed does not clear anything. Checkpoints store the complete boundary state, including that frame's emphasis, so landing exactly on a checkpoint is equivalent to replay.

| State                           | Lifetime and update rule                                             | Meaning / restrictions                                                                                                                                          |
| ------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Values, edges, placed queens    | Persistent; changed only by actual writes/rewiring                   | Allocation initializes values; removal on backtracking is an explicit write, not CSS cleanup.                                                                   |
| Visited                         | Persistent processing milestone                                      | BFS: processing a dequeued node; DFS: entered node; inorder: emitted node; Flood Fill: accepted fill. Discovery alone never sets it.                            |
| Discovered                      | Persistent until algorithm explicitly clears its discovery state     | Narrate the actual Set/map operation; do not assume that a binding named `visited` defines visual processing.                                                   |
| Frontier                        | Persistent membership/order, updated by observed worklist operations | BFS/Kahn queue order is retained; linear-scan Dijkstra uses finite-distance unsettled nodes, not a queue.                                                       |
| Pointer                         | Persistent until assignment, scope exit, or explicit clear           | Identity-based; coincident slow/fast pointers both remain represented. Null or an out-of-bounds boundary is narratable but never clamped onto a real node/cell. |
| Active range                    | Persistent until boundary change or recursive range restoration      | Representation: `[start, end)` with `0 <= start <= end <= length`; an empty interval is not absence of a range.                                                 |
| Distance / predecessor          | Persistent until an actual assignment changes it                     | Finite tentative distance is not settlement. A rejected relaxation changes neither distance nor predecessor.                                                    |
| Selected                        | Persistent tentative solution membership until explicit undo         | Track original index/node identity, not equal values. Successful first-solution return retains actual choices.                                                  |
| Active call path                | Persistent across child execution; pushed/popped on call/return      | Return restores the caller's range/path; it does not erase visited history or invent undo of retained choices.                                                  |
| Computed DP cells               | Persistent record of executed initialization/recurrence writes       | Default zero is not evidence of computation. Dependency emphasis does not itself mark a cell computed.                                                          |
| Focused / current / active edge | Transient, replaced each frame                                       | Identifies the current action, not accepted/processed status.                                                                                                   |
| Compared / dependency cells     | Transient, actual operands/reads for the frame                       | Preserve roles when two dependencies coincide. Do not highlight unexecuted alternatives.                                                                        |
| Candidate / rejected candidate  | Transient                                                            | A failed bounds check may have no legal visual target; explain coordinates in Console without inventing a cell.                                                 |
| Backtracked target              | Transient emphasis; undo effect persistent                           | Removing a queen/selection remains undone after emphasis clears.                                                                                                |
| Marked                          | A renderer channel, not an independent algorithm fact                | Derive from a documented role above. Never let an unowned mark persist simply because no later command cleared it.                                              |

The single word visited cannot mean discovery, processing, and completion interchangeably. BFS starter discovery bookkeeping and displayed processing state are deliberately distinct. The eventual matchers must recognize these operations structurally, not infer their meaning from `visited`, `seen`, or any other variable spelling. Tree traversal output occurs at its actual append/visit statement, not merely because recursion entered that node.

Existing styles remain the rendering constraint. Transient comparison/current emphasis takes precedence over persistent emphasis on the same element; underlying state remains intact and reappears next frame. Concise role labels may disambiguate overlapping roles in existing label slots, but no new color or geometry is assumed. The per-renderer fit/precedence mapping remains to be verified; if required distinctions cannot fit existing channels, record that conflict instead of claiming the table alone solves appearance.

#### Existing-style projection map

Current CSS gives Array marked/compared states the same red gradient, and Matrix marked/compared states the same red fill/stroke. Graph visited is green and marked is red; Tree visited/marked is blue and compared is red. These shared styles cannot by themselves distinguish every semantic role. Use D4's existing role-label slots, not new colors, shapes, label rows, or descriptive scene text.

| Family      | Projection using existing channels                                                                                                                                                                                                                                                          | Stable placement and overlap rules                                                                                                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Array       | Range/selection uses existing marked emphasis; current comparison uses compared emphasis. Roles use existing label and marker text, such as L/M/R, L/R/W, i/j/P, candidate, selected, best. Scalar sums/counts remain in Console.                                                           | Preserve bar width48, gap16, value/index placement. Use bounded short display roles (`L/M/R`, `i/j/P`, `sel`, `best`, `cand`), not full arbitrary variable names. Data roles remain independent even when emphasis colors coincide. |
| Matrix      | Current/dependency/candidate cells use existing marked/compared emphasis. Persistent filled values and placed queens are actual cell values; computed DP status is retained separately. Reuse marker slot for `cur`, `top`, `left`, `diag`, `done`, `try`, or `Q` as applicable.            | Preserve cell size64/gap10 and marker position at cell bottom. Transient role text takes precedence over `done`; clearing transient roles reveals computed status again. No string-input or recurrence panel.                       |
| Graph       | Processed/settled nodes use existing visited emphasis; current/candidate uses marked. Frontier uses concise ready/order labels in existing marker slots. Distance uses the existing upper distance slot. Current edges use marked-edge; active path/predecessor edges can use visited-edge. | Preserve radius, deterministic positions, edge geometry, weight labels, and both text slots. Current emphasis can override visited color without deleting persistent state. Frontier order is data, not a drawn queue.              |
| Tree        | Traversal visits use visited emphasis, current target/comparison uses compared emphasis, and active ancestor-path edges use visited-edge. Existing marker/semantic slots carry concise target/result roles.                                                                                 | Preserve radius25, hierarchy positions, and existing upper/lower text slots. Inorder node entry is path activity, not visit. Return restores caller path while visited nodes remain visited.                                        |
| Linked List | Existing marked emphasis indicates a pointer's current target; both slow/fast roles remain in the marker slot. Identity comparison uses actual node IDs, never equal values.                                                                                                                | Preserve node width116/height64 and initial layout slots. `slow/fast` must remain jointly visible at collision. Pointer movement cannot reorder nodes or reconnect edges.                                                           |

Markers are a projection of typed roles, not free-form explanatory annotations. Retain all co-located pointer identities in deterministic order; never hide one to make text fit. The approved abbreviations are display mappings only, independent of user binding names. Console uses the original operand/binding names and explains full roles. Support is bounded: if required labels cannot fit under existing readability limits, diagnose the limitation instead of changing typography, clipping a role, or adding a tooltip/overlay as a workaround.

Preserve current retained-family capacity/readability checks from `visualizationLimits.ts`: Array63 readable items, Tree39 readable nodes, Linked List20, Graph80 nodes/240 edges, Matrix53 rows/columns with a 1,600-cell capacity cap, plus the 4,096 viewBox-dimension bound. Remove only limits belonging exclusively to retired families. These are existing renderer boundaries, not a reason to increase trace limits or promise that every protocol-valid trace is visually legible.

Browser checks must assert both role text and styles at overlaps: Binary Search L=M=R; Quick Sort coincident scan/partition/pivot; Floyd slow=fast; Graph current node already visited or still in frontier; Matrix dependencies versus computed cells. Measure text bounding boxes at the fixed viewport and after existing zoom/expand actions. This mapping is an approved design, not a claim that browser fit has been verified in this session.

#### Targeted verification obligations

- Multiline comparison plus boundary write: compare before write, distinct original spans, no generated helper location.
- Short-circuited condition with a side-effect counter: unexecuted branch has no frame, highlight, or extra evaluation; instrumented result/exception matches plain execution.
- Recursive call used in an assignment: nested frames precede the caller write; child return and caller assignment have their own source spans.
- BFS enqueue/dequeue: frontier can include an unprocessed node; persistent processing emphasis cannot precede dequeue/processing.
- DP allocation and same-value base-case write: both values may be zero, but only the executed assignment establishes computed status.
- Narration-only frame after comparison: prior compared classes disappear even with an empty mutation list.
- Backtracking undo, including seek onto a checkpoint: removed choices remain removed, abandoned paths do not leak, and replay/random seek produce identical state.

### Cross-cutting verification risks

- Verify that structural matchers distinguish discovery from processing without relying on variable names; the canonical lifetimes above are requirements, not evidence that current reducers implement them.
- D4 permits existing label slots; verify the consolidated role mapping and overlap limits without introducing new styles.
- D5 settles speed control through the existing counter; seek uses the existing track/Console. Accessibility and interruption checks remain required, especially when a seek happens to move exactly one frame forward.
- D8 and the Technical Contract define function-local allocation and cyclic-list setup. Verify that neither uses final algorithm mutations as initial input.
- Reconcile the source-span rules above with the final version-2 schema and existing stale-document guards.
- D3 settles the five-family boundary. The remaining reuse audit must distinguish retired scene commands from still-required auxiliary program operations.
- Implement the bounded semantic vocabulary and supported grammar in the Technical Contract; do not substitute arbitrary string payloads.
- Empty/exhausted ranges, out-of-bounds rejected flood-fill neighbors, null list pointers, and Infinity must remain narratable without emitting illegal visual targets.

### D13: LCS result scope (accepted: A)

The current catalog has no LCS, LIS, Knapsack, or Edit Distance entry, so existing results do not settle this choice. The brief explicitly requests an LIS length, optimal Knapsack value, and Edit Distance, but calls the LCS target a correct result without specifying length versus subsequence. Both LCS variants use the same single matrix and existing layout.

Accepted option A: return the optimal LCS length. Teach character comparison, dependency selection, and recurrence writes, ending with the final matrix cell. This matches the numeric-result scope of the other DP starters and requires no reconstruction pass.

Rejected option B: also reconstruct and return one actual longest common subsequence. After table completion, trace a deterministic walk through the matrix and narrate character selection; no extra pane is allowed. This adds a real algorithm phase, tie-breaking, output accumulation, and corresponding source/trace/browser checks, rather than merely changing a displayed label.

The user selected A. LCS returns a number and stops after table completion and the result return; no subsequence backwalk or reconstruction-only semantics are required. Tests must verify both the returned length and the final DP value. This starter-scope choice does not need a separate architectural ADR. D12 was subsequently accepted as frame envelopes.

## Exact algorithm-to-scene requirements

This is the required projection map, not a claim that matchers already exist. The consolidated table below supplies the approved result and tie-breaking contracts; D13 fixes LCS to length only.

| #   | Catalog entry                  | Primary scene | Required semantics / correctness target                                                                                                                    |
| --- | ------------------------------ | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Binary Search                  | Array         | Left/right/middle, active range, actual comparison, boundary movement, found/not-found result; preserve all cells.                                         |
| 2   | Breadth-First Search           | Graph         | Discovery, ordered frontier, extraction/processing, neighbor checks, current edge, output traversal; no queue pane.                                        |
| 3   | Depth-First Search             | Graph         | Entry/visit, neighbor checks, recursive path, edge, return; output traversal, no stack pane.                                                               |
| 4   | Binary Tree Traversal          | Tree          | Inorder default; left descent, visit, right descent, return; expected inorder output.                                                                      |
| 5   | Sliding Window                 | Array         | Fixed-size maximum-sum window; entering/leaving values, left/right, range, current/best sum; see the contract below.                                       |
| 6   | Flood Fill                     | Matrix        | Bounds/value checks, current/candidate neighbor, actual writes, filled cells; resulting grid, including unchanged-color termination.                       |
| 7   | Maximum Subarray / Kadane      | Array         | Current index, current/best ranges, ending/global sums; correct max sum including all-negative input; no invented input writes.                            |
| 8   | Topological Sort               | Graph         | Deterministic Kahn, indegree updates/checks, ready frontier, processing, edge, order and cycle failure.                                                    |
| 9   | Cycle Detection                | Linked list   | Full cycle at initialization; independent slow/fast assignments, identity comparison, collision, reset and entry search; null/no-cycle cases.              |
| 10  | Lowest Common Ancestor         | Tree          | Target identity matches, recursive path, left/right return values, ancestor result; the contract requires both targets to exist.                           |
| 11  | Dijkstra's Shortest Path       | Graph         | Weighted full graph, tentative distances, extraction/frontier, settled nodes, successful/failed relaxation and predecessors; nonnegative-weight distances. |
| 12  | Longest Increasing Subsequence | Array         | i/j, actual value comparison, DP dependency, best length/predecessor; no second array pane; length-only result.                                            |
| 13  | Longest Common Subsequence     | Matrix        | Full DP grid, character comparison, diagonal/top/left dependencies, actual writes; accepted length-only result, without reconstruction.                    |
| 14  | 0/1 Knapsack                   | Matrix        | One full DP table, previous-row dependencies, include/exclude comparison, writes; optimal value without values/weights panels.                             |
| 15  | Levenshtein Edit Distance      | Matrix        | Base row/column, actual top/left/diagonal dependency reads, match/mismatch, recurrence/write; edit distance.                                               |
| 16  | Sum of Subsets                 | Array         | Candidate index, include/exclude branch, selected membership, sum/target, recursion and explicit undo; accepted deterministic first-solution contract.     |
| 17  | N-Queens                       | Matrix        | Full board, candidate, conflict witnesses, place, recurse, failure/remove; accepted deterministic first-solution contract.                                 |
| 18  | Merge Sort                     | Array         | Recursive ranges/midpoint, left/right/write references, buffer comparisons and actual destination writes, completed ranges; no temporary-array scene.      |
| 19  | Quick Sort                     | Array         | Partition range, pivot, scan/partition pointers, comparisons, swaps, pivot placement, recursion; stable bar identity on swaps.                             |
| 20  | Boyer-Moore Majority Vote      | Array         | Current index, candidate changes/comparison, count changes, verification pass; majority or explicit no-majority result.                                    |

For every row, trace assertions must name exact semantic checkpoints and original AST locations; browser assertions must inspect the projected targets, not merely command existence. No algorithm row is considered implemented because it emits a valid but incomplete trace.

### Consolidated starter contracts

This table specifies the defaults accepted at final design approval, not implemented starters. Accepted choices D1-D15 govern. D13 fixes the LCS result to its optimal length. Expected outputs below are design oracles to verify independently during implementation, not claims that current source produces them.

All numeric fixtures use finite safe integers and bounded inputs; sorting/search comparisons are numeric. Invalid shape/domain produces a diagnostic, never a plausible fabricated scene. String DP starters use ordinary JavaScript UTF-16 indexing; supplementary Unicode character/grapheme semantics are not silently promised. Graphs have explicitly declared vertices, no dangling neighbor IDs, deterministic declaration/adjacency order, and no parallel-edge ambiguity in the initial supported grammar.

Shared graph G: `A:[B,C], B:[D], C:[D], D:[], E:[]`, with vertices declared A through E. Shared tree T: root 4, left subtree 2 with children 1/3, right subtree 6 with children 5/7; targets are object identities, not necessarily unique values.

| Entry / canonical ID                            | Starter contract and default oracle                                                                                                                                                                     | Required trace + browser checkpoints                                                                                                                                                             |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Binary Search / `binary-search`                 | Ascending numeric input; return a matching index or -1, not necessarily the first duplicate. Floor midpoint. `[1,3,5,8,13,21,34]`, target 13 -> 4. Empty -> -1.                                         | Initial full array; compare index 3; left changes to 4 only at assignment; later compare indices 5 and 4; found return.                                                                          |
| BFS / `breadth-first-search`                    | Reachable traversal from a valid start; neighbors in declared order; discovery prevents duplicate enqueue. G from A -> `[A,B,C,D]`, E stays unprocessed.                                                | Enqueue A, dequeue A, process A, discover/enqueue B as distinct source actions; C's repeated encounter with D skips enqueue; all five nodes remain visible.                                      |
| DFS / `depth-first-search`                      | Recursive preorder traversal of reachable vertices, declared neighbor order. G from A -> `[A,B,D,C]`.                                                                                                   | Enter A/B/D, return D->B->A, then C; D remains visited after return; C->D check does not recurse.                                                                                                |
| Binary Tree Traversal / `binary-tree-traversal` | Recursive inorder; return values in traversal order. T -> `[1,2,3,4,5,6,7]`; null root -> `[]`.                                                                                                         | Descend from 4 before emitting it; emit 1 before 2; null returns and caller restoration; full tree exists throughout.                                                                            |
| Sliding Window / `sliding-window`               | Maximum sum of a contiguous fixed-size window; integer `1 <= k <= n`. `[2,1,5,1,3,2]`, k=3 -> 9, best interval `[2,5)`. Invalid k rejected.                                                             | First complete window sum 8; remove leaving value and add entering value only at actual arithmetic statements; window `[2,5)` gives best 9; input unchanged.                                     |
| Flood Fill / `flood-fill`                       | Four-neighbor recursive fill, order up/right/down/left; valid start and rectangular grid. `[[1,1,0],[1,0,0],[1,1,1]]`, start(0,0), color2 -> `[[2,2,0],[2,0,0],[2,2,2]]`. Same color returns unchanged. | Rejected out-of-bounds neighbor has narration but no illegal cell; nonmatching zero never fills; each accepted write persists after recursive return.                                            |
| Kadane / `maximum-subarray`                     | Nonempty numeric input; return maximum nonempty subarray sum. `[-2,1,-3,4,-1,2,1,-5,4]` -> 6, best `[3,7)`. All negative returns largest element.                                                       | Reset versus extend decision, current sum, best update; original bars never overwritten with DP sums. Strict best improvement retains first tied best; equal reset/extend retains earlier start. |
| Topological Sort / `topological-sort`           | Kahn with FIFO frontier; initial zero-indegree vertices in declaration order. G -> `[A,E,B,C,D]`. Return null if processed count is short; do not label a partial order complete.                       | Initial readiness A/E; indegree decrement before readiness enqueue; D ready only after both predecessor decrements; cyclic fixture preserves unprocessed nodes.                                  |
| Cycle Detection / `cycle-detection`             | Floyd; return entry node or null. Node identities n0->n1->n2->n3->n1 -> n1; empty/acyclic -> null.                                                                                                      | All links including cycle at frame zero; slow/fast independent assignments; collision at n3; reset then entry at n1; equal node values do not imply collision.                                   |
| LCA / `lowest-common-ancestor`                  | Binary tree with two existing target node references, possibly identical; return ancestor node. T targets1/3 -> node2. Missing/foreign targets rejected as outside the starter precondition.            | Target identity match; null subtree return; left/right results at node2; return node2 through root4 without falsely marking root as LCA.                                                         |
| Dijkstra / `dijkstra-shortest-path`             | Accepted linear scan, nonnegative weighted directed graph; return distance map. A->B4/C1, B->D1, C->B2/D5, D/E no edges -> A0/B3/C1/D4/E Infinity.                                                      | C improves B from4 to3, B improves D from6 to4, unsuccessful relaxation leaves state unchanged; E stays unreachable. Equal minima use declaration order.                                         |
| LIS / `longest-increasing-subsequence`          | Array-based quadratic DP, strict increasing comparison; return length only. `[10,9,2,5,3,7,101,18]` ->4; empty ->0; equal values do not extend.                                                         | Compare j/i in original array; successful DP length update versus failed comparison; internal length/predecessor state never replaces input bars or creates a second array.                      |
| LCS / `longest-common-subsequence`              | Single allocated `(m+1)x(n+1)` matrix; row-major recurrence. `ABCBDAB` and `BDCABA` -> length4. Empty string ->0. Return the optimal length only under accepted D13.                                    | Explicit base-case writes; match uses diagonal; mismatch reads top/left; current cell written only after evaluation. No reconstruction phase.                                                    |
| 0/1 Knapsack / `zero-one-knapsack`              | Positive integer weights, nonnegative integer values/capacity, equal input lengths; return optimum value. Weights[2,3,4], values[4,5,7], capacity5 ->9. Empty items/capacity0 ->0.                      | Previous-row dependency cells; item too heavy excludes include branch; selected include/exclude result written; inputs narrated, not extra panels.                                               |
| Edit Distance / `levenshtein-edit-distance`     | Unit insertion/deletion/substitution costs; return numeric distance. `kitten` -> `sitting` gives3; empty input gives other length.                                                                      | Base row/column; matching diagonal versus mismatch top/left/diagonal; same-value writes still recorded; no edit-script reconstruction phase.                                                     |
| Sum of Subsets / `sum-of-subsets`               | Accepted first-solution search, nonnegative integers/target; include before exclude; return selected original indices or null. [3,4,5], target9 ->[1,2]; target0 ->[].                                  | Include3, failed branch, explicit deselection, include4/5; return retains only indices1/2. Duplicates remain distinct indices.                                                                   |
| N-Queens / `n-queens`                           | Accepted first solution; positive integer board size, columns left-to-right and rows ascending. Mutate zero board, return Boolean. n4 ->true, rows by column[1,3,0,2]; n2/3 ->false and empty board.    | Candidate conflict, placement, recursive failure, explicit removal, later success; no candidate represented as placed before assignment.                                                         |
| Merge Sort / `merge-sort`                       | Stable recursive half-open ranges; choose left on equal values; internal copied buffers; return the same sorted primary array. [4,2,4,1,3] ->[1,2,3,4,4]. Empty/single unchanged.                       | Split, nested range restoration, comparison of buffered values, actual destination write, remainder copy; constant primary bar count and no buffer scene.                                        |
| Quick Sort / `quick-sort`                       | Recursive Lomuto partition, last element pivot, strict less-than scan, deterministic source. [4,2,4,1,3] ->[1,2,3,4,4], same primary array returned. Empty/single unchanged.                            | Scan comparison, actual swap, pivot placement, recursive subranges; existing stable item IDs and SVG objects survive swaps, including duplicates/self-swap.                                      |
| Boyer-Moore / `boyer-moore-majority-vote`       | Numeric input; candidate/count pass followed by verification; return majority value or null. [2,2,1,1,1,2,2] ->2; [1,2,3] and empty ->null.                                                             | Candidate reset, increment/decrement, verification recount; do not claim majority before verification, no counter chips inside scene.                                                            |

Every row receives a separate algorithm-result test, trace/source test, and browser case. Tests may be parameterized in a small number of files; do not build a plugin registry or one testing framework per algorithm. IDs select catalog fixtures in tests only, never instrumentation or renderer behavior. Existing IDs shared by retained entries are legitimate, not obsolete matches to delete blindly.

Sorting identity clarification: existing Array rendering already joins on stable item IDs, not values. Preserve swap-owned element IDs for Quick Sort. Merge Sort buffer-copy assignments can temporarily duplicate values; keep stable destination-slot identity for writes instead of assigning one element ID to two simultaneously visible bars. This follows actual write behavior, retains all SVG objects, and does not pretend a copy assignment is a swap.

Merge-buffer comparisons carry actual captured buffer operand values and their copied-from provenance. Once a source slot has been overwritten, do not issue a live-cell comparison claiming its current value is the buffered operand. Use existing role labels such as `bufL`/`bufR` to identify origin references, and narrate the actual buffered values in Console. Destination writes remain live-array updates. Include a regression checkpoint where a buffered operand differs from the current value at its origin slot; no extra buffer scene or invented swap is permitted.

## Technical contract

The following completes engineering choices that follow from D1-D15. It was accepted in the final design review; it is a specification, not an implementation. Internal TypeScript helper names may follow existing conventions; responsibility boundaries, supported behavior, and serialization semantics must not be changed silently.

### Primary initialization and supported JavaScript grammar

Keep Acorn and the current structure dispatcher. Replace global spelling searches with lexical binding resolution and an explicit supported-operation analysis. Each binding has one declaration/scope identity; consistent renaming preserves the recognized pattern. Analyze all primary aliases and reachable supported helper calls before emitting edits. A match is accepted only if every potentially relevant read/write/call has a supported treatment; otherwise emit the existing unsupported/source-contract diagnostic instead of a partial visualization.

- One synchronous top-level invocation starts the observed algorithm after setup. Direct function declarations, ordinary parameters, supported recursive calls, block-local declarations, `if`/`else`, `for`/`while`, early return, and short-circuit expressions are supported where recognized. No arbitrary callbacks, dynamic dispatch, promises, generators, getters/setters, proxies, eval, prototype modification, or unresolved escapes of primary storage. Unrelated readable source is not assumed traceable merely because JavaScript can execute it.
- Primary Array candidates are literal arrays passed through resolved bindings to recognized scans/searches/partitions/recursive ranges. Internal DP arrays, output arrays, selected-index arrays, and merge buffers have auxiliary roles established by their uses. Do not choose the first array. Reject absent or ambiguous ownership. Empty literal input can still be identified from supported uses, not runtime element type alone.
- Primary Matrix candidates are rectangular literals or the bounded allocation `Array.from({ length: rows }, () => Array(columns).fill(0))`, at setup or inside a supported function. Both built-ins must be unshadowed; dimensions are bounded integer literals, resolved numeric parameters, sequence lengths, or pure addition/subtraction of these. The callback has exactly the fresh-row construction shape. Reject shared row aliases such as filling an outer array with one row. Capture the actual allocation once; do not statically invent its values or execute it twice.
- Before a recognized allocation, evaluate each dimension once and enforce source/protocol bounds before allocating. Capture the successful complete grid before base-case/recurrence writes. The initial root invocation and allocation setup are baseline, not frames requiring a nonexistent matrix. Later recursion is traced normally. LCS/Edit Distance empty strings still allocate the base row/column; empty-item Knapsack still allocates its base row.
- Graph input is a static object with explicitly declared vertex keys and ordered adjacency arrays. Unweighted neighbors are string IDs; weighted neighbors are records `{ to, weight }` with finite nonnegative weights for the shortest-path pattern. Reject dangling IDs, unsupported object semantics, and mixed ambiguous neighbor shapes. Own declaration order supplies deterministic ties; no hidden sort changes execution order. Direction is represented by adjacency, not inferred from an algorithm name.
- Tree input is a finite object tree `{ value, left, right }` with null children, or a null root. Shared children/cycles are invalid Tree ownership. Targets passed to LCA are resolved object references obtained through supported child paths; validate the existing-target precondition without turning a foreign node into a value-based match.
- Linked List input is a static chain of `{ value, next }` objects, optionally closed into a cycle by a bounded setup assignment between resolved existing node references before the algorithm invocation. Capture after that setup, preserving every allocated reachable node/link in frame zero. Static setup rewiring is not an algorithm frame and does not require a retained runtime `setNext` command. Reject unknown or effectful setup; never use final algorithm state as initialization.
- Supported auxiliary operations include ordinary numeric arithmetic/comparisons, direct indexed reads/writes, destructuring swaps, `slice` for merge buffers, `push`/`pop`/`shift` on role-resolved collections, Set membership updates/checks, direct map/record state for graph distances/indegrees, and bounded `Math.min`/`Math.max`/`Math.floor`. Recognize lexical receivers and whitelisted operation shapes, not method spelling on arbitrary objects. Preserve actual argument evaluation and method return values.

Supported pattern families, not algorithm selectors:

| Family      | Structural patterns that must be recognized                                                                                                                                                                                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Array       | Binary boundary narrowing; fixed-window entering/leaving arithmetic; rolling best aggregate; pairwise recurrence over original values plus auxiliary DP; candidate/count scan with verification; recursive include/exclude collection updates; recursive range split with buffered merge; pivot scan with in-place swaps. |
| Matrix      | Recursive four-neighbor bounds/value guards and fill; row/column DP with previous-row/column/diagonal dependencies; capacity-indexed previous-row recurrence; candidate/conflict loops with placement, recursion, and explicit removal.                                                                                   |
| Graph       | Queue frontier with discovery checks and extraction; recursive adjacency traversal with discovery guard; indegree accumulation/decrement and zero-ready insertion; scan for minimum finite unsettled distance followed by weighted relaxation.                                                                            |
| Tree        | Null/identity guards, direct child recursion, output append between child calls, and return composition from left/right subtree results.                                                                                                                                                                                  |
| Linked List | Null/next guards, independent single/double next-reference movement, reference equality, and reset/lockstep entry search.                                                                                                                                                                                                 |

Method and property names intrinsic to the supported data representation are legitimate syntax contracts; catalog IDs, algorithm function names, variable spellings, or full-source substrings are not selectors. Do not retain a dedicated recognizer branch for a retired catalog entry merely because it happens to share a helper with a live pattern.

Compose nested edits from the original AST bottom-up, applying one replacement per outer span; do not submit overlapping independent edits to the current overlap-rejecting edit utility. Generate hygienic temporary names from the source's binding inventory. Preserve lvalue base/index evaluation once before a write and receiver/argument order for supported method calls. Keep native short-circuit control flow rather than eagerly evaluating operands in a generic helper. Do not add a parser/code-generator dependency or attempt general JavaScript interpretation for this bounded contract.

### Semantic fact vocabulary and ownership

Use a bounded discriminated union of observed operations, not arbitrary narration strings. Each variant includes the responsible targets/operands and actual result sufficient for Console. Compact operand descriptors distinguish source binding names from visual roles and identity references; buffer operands carry copy provenance without being mistaken for live cells. Plain values support finite numbers, strings, booleans, and null; use explicit tags for undefined, positive/negative Infinity, and node references. Do not serialize object graphs or convert Infinity/undefined silently to null. Reject unsupported NaN/BigInt/symbol/function values with a trace diagnostic rather than misrepresent them.

| Operation variant | Required facts and narration responsibility                                                                                                                                                                                             |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `compare`         | Operator, evaluated operand descriptors/values, Boolean result; includes scalar, cell, membership-result, bounds, and node-identity comparisons. No unevaluated short-circuit operand.                                                  |
| `assign`          | Target binding/cell/node metric/pointer, old and stored values, optional actual arithmetic operands/dependency references; includes simple/compound assignment and increment/decrement with their real expression result.               |
| `swap`            | Two primary-array locations and their before/after values; only a recognized atomic source swap owns the swap command. Separate copy assignments are not silently collapsed into a swap.                                                |
| `collection`      | Actual append/remove/enqueue/dequeue or membership add/delete/check, role-resolved collection, item/key, outcome and changed membership/order as applicable. Auxiliary selection/frontier/output roles do not create standalone scenes. |
| `call`            | Resolved callee declaration identity, compact argument values/references, caller scope, entered scope identity and primary target/range when applicable. Records entry, not the callee's eventual result.                               |
| `return`          | Exiting scope, actual return value, caller identity, and optional result role derived from the supported return composition. Includes null and first-solution results; does not infer global success solely from position.              |

Also include a `control` variant for actual `break`/`continue` transfers, with the original transfer statement and resolved target loop. It can explain a skipped candidate without pretending a condition alone performed the transfer. Do not emit redundant branch-entry narration for every syntactic block.

Dependency reads and arithmetic inside one assignment are facts of that assignment, not obligatory extra frames. A separate source comparison still has its own frame before the write. Selection and undo are actual collection/write operations with resolved roles; do not create duplicate synthetic choose/backtrack events around the same source action. Output appends can supply traversal visit milestones without relying on `console.log`.

Explicit returns use the original ReturnStatement span. For a supported function falling through without a ReturnStatement, record one completion/undefined-return frame at its original caller CallExpression span, which is already available in scope state. Do not invent a generated return line or emit both explicit-return and implicit-completion frames for the same exit. Tests cover both paths and verify that the caller's subsequent assignment comes afterward.

Runtime helpers capture these facts and related commands from the same once-evaluated operation. The existing trace-console feature owns a pure exhaustive formatter. Unknown variants fail validation; there is no command-name fallback. The formatter uses actual source binding names as data but never selects an algorithm by their spelling. Result collections are bounded typed values/identity lists, not renderer-owned output history.

### Scene command vocabulary and removal inventory

Keep commands as the scene-reduction vocabulary inside frames. Their payload details remain structure-specific. Semantic facts explain the program; scene commands project that same action. A command cannot change a different value/target from the observed operation without validation failure. Every retained command must have an emitter, semantic validation, reducer path, and projection or an explicitly required reconstruction responsibility.

| Concern          | Retain/adapt                                                                                                                                                                                                             | Remove or replace                                                                                                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Initialization   | `scene.init` and five `*.create` commands, one complete primary scene. Include full static connectivity and initial stable item/node identities.                                                                         | Auxiliary `context.input`, metric chips, `input.focus`, `input.set`, `metrics.set`, and free-form `message` narration. No `input: 0` or unused context renderer.                          |
| Array            | `array.set`, `array.swap`, `array.compare`, `array.compareValue`, `array.focus`, `array.mark`; bounded typed roles and half-open ranges, persistent pointers/selections versus transient comparison/current state.       | Hidden DP overwrite conventions, redundant original-value state with no retained consumer, arbitrary unowned marker names. Preserve initial values in initialization/checkpoints instead. |
| Matrix           | `matrix.set`, `matrix.compare`, `matrix.mark`, `matrix.visit`; dependency/current/candidate roles, explicit computed-cell and filled-cell status.                                                                        | `matrix.swap`, `matrix.region`, `matrix.lines`, diagonal-reference/original-zero markers and rotation/zeroing/spiral-only branches. No new catalog pattern requires those operations.     |
| Tree             | `tree.visit`, `tree.compare`, `tree.mark`; target/result roles and recursive-path projection from recorded scope state.                                                                                                  | Runtime root/child/value mutation, add/remove/swap operations, `tree.checkBounds`, `tree.setDepth`, `tree.frontier`, their result labels and old BST/depth/level-batch matchers.          |
| Graph            | `graph.visitNode`, `graph.visitEdge`, `graph.markNodes`, `graph.markEdges`, `graph.distance`, `graph.nodeMetric`, `graph.frontier`. Add explicit discovery and predecessor updates for their distinct persistent state.  | Runtime topology/node-value/edge-weight mutations with no supported source path. No standalone queue/heap scene or bucket simulation.                                                     |
| Linked List      | `linked-list.pointer`, `linked-list.mark`, and an identity-based comparison command; the version-1 value-comparison semantics are not retained under the same meaning. Stable initial layout slots remain authoritative. | Runtime add/remove/head/tail/next/previous/value mutation and visited-by-pointer conflation; reversal/merge-only recognizers and previous-link rendering without a live source path.      |
| Shared recursion | Two bounded scope commands: enter and leave. Enter records scope identity, primary targets, and range/role context; leave validates stack order and restores the caller's projection context.                            | Renderer-owned recursion stacks, per-algorithm call-history services, or reconstructing recursion by grouping equal source lines.                                                         |

The scope commands are `scope.enter` and `scope.leave`; distinct Graph additions are `graph.discoverNode` and `graph.predecessor`. Their payloads respectively identify the entered/exited scope and projection context, the actually discovered node, and a node's assigned predecessor or null. A predecessor update validates a real directed edge to that node; clearing a predecessor is explicit. No renderer derives discovery from a visit or predecessor from a highlighted edge.

Scope commands serve recursive Array/Matrix/Graph/Tree patterns. Scene state starts with a baseline root scope numbered0; nested scope IDs use their entering frame position, not UUIDs. The root invocation/argument binding establishes initialization rather than a separate educational call step, consistently with D8. It has no initial active/visited emphasis. The root's actual return closes scope0; a completed successful trace has no unclosed scopes. Supported starters end in the single root invocation, so no unmodeled post-return primary mutation is permitted.

Enter saves caller-owned pointer/range context and establishes callee context; leave restores it. Values, visited/discovered sets, distances, and selected choices are not implicitly rolled back on return. Only actual program undo writes remove choices. Frame-local current/compared emphasis is cleared at every frame boundary independently of scope restoration. Iterative root functions also close the baseline scope at their final return, without creating an extra recursion pane.

Marks use a bounded structure-specific role union, not arbitrary user text; role determines lifetime. Empty targets clear a persistent role. Focus payload omissions preserve persistent pointers/ranges, while explicit null clears them; frame-local focus clears automatically. Pointer state can record an exhausted boundary (-1 or length where meaningful) without treating it as a legal cell. Scene references must always be valid; invalid attempted coordinates belong only in semantic facts. Half-open intervals satisfy `0 <= start <= end <= length`; null means no active range, and equal endpoints mean an empty range.

Complete removal inventory: retired Stack/Queue/Hash Table schema variants, dispatcher branches, tracer methods, reducers/validators/renderers and exclusive CSS/limits; old catalog-only matchers and imports; abandoned tests/fixtures/descriptions; original `StackComparisonOperator` compatibility alias; unused context renderer; and any helper left with neither a source emitter nor required validation/reconstruction caller. Extract shared helpers before deleting old modules. Generic tests for evaluation order, stale source, and seek correctness must move to live paths rather than disappear with retired APIs.

Current IDs removed or renamed in live source/fixtures: `two-pointers`, `spiral-matrix-traversal`, `rotate-matrix`, `matrix-zeroing`, `maximum-depth-binary-tree`, `binary-search-tree-validation`, `level-order-traversal`, `balanced-parentheses`, `monotonic-stack`, `largest-rectangle-histogram`, `topological-sort-kahn`, `sliding-window-maximum`, `grid-breadth-first-search`, `reverse-linked-list`, `linked-list-cycle`, `merge-two-sorted-lists`, `two-sum`, `group-anagrams`, and `longest-consecutive-sequence`. Topological Sort and Cycle Detection remain under their new canonical IDs; Binary Search and Maximum Subarray retain existing IDs. The acceptance check compares exact final membership to the 20 canonical IDs, not only this denylist. Historical discussion in ADRs is not a live obsolete runtime path.

### Validation and resource budget

Use strict schemas at import and worker acceptance. Frame operations require complete original-source spans under the chosen convention. Initialization is exactly one scene init plus one matching create; scene/structure changes after initialization are rejected. Command source fields are not permitted in version 2. Validate all entity targets, identities, ranges, role uniqueness, rectangular shape, static ownership/connectivity, call-stack nesting, and operation/command correspondence before publishing a trace.

Retain existing source256,000-byte, command50,000, collection20,000, matrix2,000-row/2,000-column/1,000,000-cell and per-string16,384-character bounds. Additional bounds: 50,000 frames, nesting 128 for recorded semantic values/call scopes, and 16 MiB aggregate UTF-8 serialized trace size. The actual supported value grammar should be shallow; the nesting limit is a rejection guard, not support for arbitrary nested objects. Default catalog inputs must remain far below both runtime and renderer readability limits.

Use compact JSON for new exports and count its UTF-8 bytes incrementally at frame emission; do not stringify the full growing trace after each append. Count source and initialization once. On file import, reject oversized files before reading/parsing, then validate complete content and aggregate bounds. No renderer-specific limit may be bypassed because a larger trace is protocol-valid. All limit/unsupported errors use existing diagnostic channels, not fabricated algorithm results or raw trace-command narration.

Validation may recompute a local comparison/arithmetic relation from recorded operands to detect inconsistent data; this is not re-executing the source or re-deciding algorithm control flow. It cannot prove a hand-authored trace genuinely came from its embedded source. Cross-check stored scene values, old/new write facts, legal frontier transitions, predecessor edges, and identity comparisons where prior state supplies the evidence. Imports never execute their source for verification.

## Verification design: requirements already fixed

### Actual repository commands

The later implementation must pass `npm run typecheck`, `npm run lint`, `npm run format:check`, `npm test`, and `npm run build`. `npm test` currently names three files explicitly; new coverage will not run automatically without updating that command or discovery. Do not claim a current `test:browser` script. The approved plan below adds Playwright Chromium and a separate browser command during implementation; neither has been installed or added in this documentation session.

### Three independent oracles for every algorithm

1. Algorithm: execute uninstrumented and instrumented source against independent expected outputs/mutations, not the narrated result. Include nominal, empty/minimal where supported, failure/no-result, duplicates/ties, and algorithm-specific counterexamples. The current runner discards return values; design a test capture path without teaching users to write tracing code or adding an unnecessary production result API.
2. Trace: strict schema plus stateful semantics; original-source span checks; legal identities/indices; full initialization; frame coverage/order/limits; semantic operand/result checks; exactly-once narration. Exercise unsupported syntax and preserve side effects, short-circuiting, and exceptions.
3. Browser: real DOM/SVG and existing Monaco decoration, using the same source and known checkpoints. Assert values, identities, current/persistent classes, pointer targets, dependency targets, links, and absence of extra scenes. Compare reverse/random reconstruction with sequential replay.

### Required regression checklist

- Wrong Monaco line, wrong narration location, missing-source clearing, changed-source staleness, and a generated-helper offset accidentally exposed.
- Raw command labels or duplicate narration; scene mutation before its responsible operation.
- BFS discovery mistaken for processing; DFS recursive-path ownership lost; null returns and repeated calls mapped to the wrong invocation.
- Dijkstra write on failed relaxation; unreachable/tied-distance behavior; frontier not updated with actual code.
- DP dependency/write ordering; no fabricated cell write on a mere comparison.
- N-Queens queen removal and Sum of Subsets deselection after undo, including nested failed branches.
- Merge Sort temporary buffers appearing as scenes; Quick Sort replacing keyed bars or mishandling equal values.
- Slow/fast pointer desynchronization, node identity confused with equal values, and absent initial cycle link.
- Every checkpoint crossed by forward/backward/random seek; equal final state from replay and reconstruction.
- Interrupted D3/CSS transitions, play/pause, reset during animation, changed speed, and switching trace/session must not leave stale classes or detached ghost elements.

### Browser path

For each of the 20: load, verify complete initialized structure, Run, Next, Previous, random seek, Play, Pause, Reset, and change speed through the approved interaction. At predetermined semantic checkpoints verify scene, active narration, and Monaco together. Screenshot/computed-style checks must protect current appearance; DOM identity checks are required for sort swaps. Tests must not infer correctness solely from screenshot similarity or successful trace generation.

### Browser verification harness

No installed package currently provides a browser-test harness. Approved later addition: `@playwright/test` as one development dependency, one Chromium project, one configuration, and parameterized catalog coverage under `tests/browser/`. Keep existing `node:test` plus Vite SSR loading for non-browser checks. This is an approved implementation dependency, not an installation or a claim that a browser script exists today.

Use Playwright's built-in server lifecycle rather than custom process management. Its `webServer` configuration starts a local server and checks readiness; use the actual `npm run dev` command with an explicit test port and `--strictPort`, and reject an already occupied test port rather than risk testing stale code. See [official web-server configuration](https://playwright.dev/docs/test-webserver). The later script: `test:browser` runs `playwright test`; the final gate must also install the matched Chromium binary before its first run.

Use web-first locator assertions for visible values/classes, the active narration row, and existing Monaco decoration; wait on semantic state rather than arbitrary sleeps. Playwright supports retrying assertions for DOM conditions; see [official assertions](https://playwright.dev/docs/test-assertions). Pin viewport and browser version for appearance comparisons; use exact DOM/state assertions as the semantic oracle, not pixel similarity alone.

Browser acceptance procedure for each table row:

1. Load through the real catalog UI and Run through the worker. Assert frame zero contains the complete primary structure, no algorithm narration, and no playback decoration. A static pre-run preview must not be mistaken for an executed trace.
2. Reach the listed checkpoints with real Next/track controls. Expected values, source spans, and operation facts come from checked-in test expectations, not from asking production narration what should be true.
3. At each checkpoint assert the scene targets/values, current Console text/position, and Monaco's decorated original line together. Use actual SVG attributes and existing bound IDs. Add only nonvisual test selectors if necessary; do not expose a second playback engine or bypass UI controls.
4. Step backward and forward; seek across a checkpoint, to zero, to the end, and to fixed nonmonotonic positions. Compare the normalized DOM projection with sequential replay. Normalize away animation intermediates, not semantic roles or values.
5. Exercise Play/Pause, all three approved speed settings, Reset, and a seek exactly one position forward. Only adjacent forward playback/Next may animate; seek and backward projection must settle immediately with no pending transition that can overwrite them later.
6. Save actual SVG element references before a swap and verify identity afterward; for Merge Sort verify constant bar count through writes and the absence of temporary-array SVG roots. For both backtracking entries verify undo before and after random seek.
7. Cover keyboard activation of Console rows, the timeline, and the speed counter. Check source edits, wrong-tab selection, and import binding separately at the shared integration layer.

Algorithm test capture contract: reuse the current Vite SSR test-loading pattern. In test memory only, capture the supported final top-level invocation's return using its AST span while preserving the instrumented body's original source; run both original and instrumented bodies against the same independent expected result. Do not add a production return-value API merely for tests. Preserve identity comparisons for node-returning algorithms before normalizing to fixture IDs for assertions. The exact helper must prove that test capture does not change evaluated arguments, source spans, or runtime exceptions.

Replace obsolete Stack-only test coverage with live-path evaluation-order and comparison regressions. Update `npm test` to include all actual non-browser test files; keep browser tests separate so neither runner accidentally collects the other's files. Do not weaken existing generic source/stale-trace protections to make the replacement pass.

## History ownership: all 30 existing commits

This is an inspected allocation basis. Final replacements and message changes depend on the support/serialization decisions; no rewriting is authorized in this session. Original SHA values below identify old milestones, not future hashes.

| #   | Original SHA and subject                                                         | Refactor ownership / dependency                                                                                                                                                     |
| --- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `0d3b153` feat(app): initialize feature-oriented architecture                    | Keep real bootstrap/config responsibility. Reconcile final dependency setup here only where historically coherent.                                                                  |
| 2   | `7254888` feat(ui): build catalog and component shell                            | Preserve unchanged shell; no redesign responsibility.                                                                                                                               |
| 3   | `77aaa4f` feat(editor): add Monaco editor and starter code                       | Editor/catalog types and ordinary-JS starter boundary as appropriate; depends on shell.                                                                                             |
| 4   | `a82902f` feat(ui): add visualizer workspace and editor tabs                     | Preserve tabs and document identity; existing layout.                                                                                                                               |
| 5   | `3904db3` feat(ui): add collapsible workspace layout                             | Preserve existing collapse behavior.                                                                                                                                                |
| 6   | `b662ba4` feat(protocol): implement trace protocol and validation                | New frame/semantic serialization contract, validation, support union; impacts nearly every later concern.                                                                           |
| 7   | `74210a1` feat(scene): implement scene reducer and state                         | Frame reduction, state lifetimes, identity/path/frontier ownership; depends on protocol.                                                                                            |
| 8   | `5c67f8e` feat(sandbox): implement worker lifecycle infrastructure               | Keep lifecycle/timeouts/cancellation; protocol payload changes only as needed.                                                                                                      |
| 9   | `163b6d0` feat(tracer): add typed trace command emitter                          | Typed semantic/frame emission and limits; reword if command-only description becomes inaccurate.                                                                                    |
| 10  | `bdf7c44` feat(runner): add strict typed execution and trace capture             | Execute emitted contract, preserve failures, return trace; no narration from silenced console.                                                                                      |
| 11  | `901bd12` feat(sandbox): integrate runner execution                              | Worker result transport.                                                                                                                                                            |
| 12  | `fbff0e0` feat(app): integrate sandbox run orchestration                         | Accept/reject complete traces and stale run results.                                                                                                                                |
| 13  | `865a833` feat(playback): add checkpointed playback controls                     | Logical-frame indexing, seek, reconstruction and boundary checkpoints.                                                                                                              |
| 14  | `3057a99` feat(ui): integrate trace playback controls                            | Approved frame controls, seek/speed interactions, existing layout integration.                                                                                                      |
| 15  | `89a6268` feat(instrumentation): implement array instrumentation                 | Array AST semantic actions and evaluation-preserving transformations.                                                                                                               |
| 16  | `c2f1dd5` feat(instrumentation): expand structure-aware trace coverage           | Shared AST/binding/recursion support and remaining structure families, not catalog identity.                                                                                        |
| 17  | `b052a19` feat(ui): surface semantic trace execution status                      | Fail-closed diagnostics and unsupported/incomplete trace status.                                                                                                                    |
| 18  | `1f17e4d` feat(console): show trace steps in the console                         | Semantic narration projection and frame selection; reword to describe program narration.                                                                                            |
| 19  | `66ae7a0` feat(file): import and export trace JSON                               | Version/compatibility policy and provenance validation for imported traces.                                                                                                         |
| 20  | `8bd0476` feat(visualization): establish D3 scene rendering                      | Common scene projection and Array identity/role behavior; keep styling.                                                                                                             |
| 21  | `9b09165` feat(visualization): render matrix stack and queue scenes              | Matrix dependencies/backtracking; standalone Stack/Queue removed under D3. Reword to describe Matrix rendering.                                                                     |
| 22  | `f916b99` feat(visualization): render linked list and hash table scenes          | Linked-list pointer/identity/layout behavior; standalone Hash Table removed under D3. Reword to describe Linked List rendering.                                                     |
| 23  | `3dbf3e9` feat(visualization): render tree scenes with D3 hierarchy              | Tree recursive path/visit/result projection.                                                                                                                                        |
| 24  | `8740fd5` feat(visualization): render graph scenes with deterministic D3 layouts | Graph discovery/processing/current edge/frontier/distance projection.                                                                                                               |
| 25  | `cba7bc9` feat(editor): enforce visualization source contract                    | Final supported JavaScript/initialization contract and diagnostics; reconcile early instrumenters.                                                                                  |
| 26  | `dcab3b5` feat(catalog): add interview-focused algorithms                        | Exact 20 starters/descriptions/IDs plus structural integration fixtures; reword for new scope.                                                                                      |
| 27  | `fafcfb6` fix(visualization): correct queue playback animation                   | Generalize existing adjacency guard to every retained renderer, seek interruption and correct identity transitions. This is real work even if Queue is removed; reword accordingly. |
| 28  | `b321d43` feat(ui): enable zoom and expand controls                              | Preserve zoom/pan/expand behavior with new frame updates.                                                                                                                           |
| 29  | `098618d` feat(editor): highlight active code line during playback               | Bind selected frame/console seek to existing original-source decoration; retain sole ownership.                                                                                     |
| 30  | `7b0d3bf` refactor(architecture): consolidate and harden codebase                | Reconcile final split architecture, remove obsolete paths, preserve new coverage rather than replay old test deletions, finalize docs and whole-system gates.                       |

### Rewrite safety and likely conflicts

No broad commit is independently rewritable without replaying its dependents. Protocol -> scene/tracer -> runner/worker -> playback/imports is a dependency chain; instrumentation depends on emitter and source contract; visuals depend on scene and playback semantics. UI-only unchanged milestones can remain unchanged logically, although ancestor rewrites change their hashes.

The final commit split monolithic validators/reducers/instrumenters into current subdirectories, replaced playbackMachine with playbackReducer, replaced useAlgorithmExecution with useTraceSession, changed dependencies, and deleted broad source-contract/console/serialization/visualization tests. It is the highest conflict risk. Earlier amendments must use files that exist at their historical stops, then port changes semantically into current split files. Do not restore deleted obsolete test expectations or overwrite new coverage when replaying that commit.

The catalog milestone also changed protocol/reducer/tracer/renderers and added many structural recognizers; it is not a JSON-only commit. The animation milestone spans UI, D3Scene, renderers, and viewBox transitions. Source-highlighting integration changes timeline, hook, MainPage, and editor together. Ownership must follow these dependencies rather than mechanically cherry-picking current paths.

Later execution strategy, conditional on final design approval:

1. Reverify branch, live remote, clean worktree and exactly 30 commits. Preserve reviewed design documents before any rewrite. Record SHA, tree, chronological subjects, and a local backup branch/tag without creating a commit.
2. Rewrite the existing sequence, amending/replacing concerns at the owners above and rewording changed responsibilities. Preserve each meaningful slot. Do not add fixup commits and hope the count will be repaired later.
3. If a milestone becomes empty, allocate genuine cohesive work to it before proceeding. Slot 27 can own generalized playback-safe animation; slots 21/22 retain genuine Matrix/Linked List work after the accepted removal of auxiliary scene families. Never use `--allow-empty` as a count workaround.
4. Resolve historical-path conflicts semantically, preserving frame/source invariants. Run feasible layer checks at affected milestones and the complete final gates at slot 30.
5. Verify exactly 30 nonempty meaningful commits, coherent subjects, no obsolete catalog identities, no unreachable specialized paths, and a clean worktree. Compare the resulting tree with the reviewed implementation, not only commit count.
6. Publishing rewritten remote history requires a separate explicit authorization at implementation time and an exact remote lease; no push is part of this design session.

## Implementation sequence for a separately authorized implementation

This is sequencing guidance for later authorized implementation, not permission to begin it. Follow historical ownership without creating temporary implementation commits or fixups that become commit 31.

1. Preserve the reviewed design and original 30-commit history; inventory obsolete IDs and runtime paths before removal. Establish independent result fixtures for the exact 20 entries and baseline appearance checks. Use the historical ownership table and approved protocol/browser contracts to select the edit stops.
2. Define version-2 source/frame/semantic-fact validation, initialization boundaries, and bounds at the protocol owner. Implement deterministic frame reduction and boundary checkpoints at scene/playback owners. Verify narration-only frames, empty ranges, unreachable distance, and backward reconstruction before expanding catalog coverage.
3. Extend typed runtime emission, binding discovery, and evaluation-preserving instrumentation. Reuse structure-owned modules; no algorithm dispatch. Complete Binary Search as a vertical slice through worker, Console, timeline, and Monaco to verify source/action ownership end to end.
4. Add retained capabilities in dependency order: Array ranges/writes/swaps; Graph discovery/frontier/weighted relaxation; Tree and Linked List identity/recursion; Matrix allocation/dependencies; selection/undo for backtracking. Temporary program arrays/maps remain internal unless selected as the sole primary scene.
5. Replace the catalog and stale fixtures with the reviewed 20 contracts. Add algorithm-result and trace/source checks alongside each family, then its browser cases. Unsupported-source tests guard against false-positive instrumentation. Schema or return-value success alone does not complete a row.
6. Finish integration using existing controls, Console rows, tabs, styles, and decoration ownership. Apply animation eligibility/cancellation to every retained renderer. Implement safe source-bearing imports and stale-source rejection without overwriting code.
7. Reconcile the final architecture split, remove retired APIs and unreachable paths, and preserve replacement tests through historical test-deletion conflicts. Run all actual scripts plus the approved browser command; verify exact catalog membership, 30 meaningful commits, coherent messages, and a clean worktree.

Tests belong with their layer's historical owner; shared harness setup belongs at the first milestone that needs it. The final refactor stop must not erase earlier replacement coverage. Work in each stop's historical file structure rather than copying future imports backward.

### Required historical message updates

Keep the same 30 chronological responsibility slots, not inaccurate wording. Approved rewordings:

| Slot | Approved subject                                             |
| ---- | ------------------------------------------------------------ |
| 9    | `feat(tracer): emit source-action frames and scene commands` |
| 13   | `feat(playback): add checkpointed logical-frame controls`    |
| 18   | `feat(console): narrate program operations and seek frames`  |
| 19   | `feat(file): import and export source-bearing traces`        |
| 21   | `feat(visualization): render matrix scenes`                  |
| 22   | `feat(visualization): render linked list scenes`             |
| 26   | `feat(catalog): add twenty core algorithm starters`          |
| 27   | `fix(visualization): make playback animations seek-safe`     |

Other subjects retain their inspected responsibility unless implementation evidence requires a truthful rewording. No no-op milestone or fabricated feature may fill an empty slot.

## Acceptance criteria and approval

The completed implementation must satisfy all of these, not merely generate traces successfully:

1. Exact catalog equality: 20 canonical IDs/names/structures in the consolidated tables, no additional entry, stale live description, or old-ID dispatch. All ordinary starters meet the bounded source contract and remain tracer-free.
2. Every default and edge-case fixture has an independent algorithm-result oracle, legal source-bearing trace assertions, and the specified real-browser checks. Default traces stay within runtime, byte, frame, command, and existing visual readability limits.
3. At every checked position, Scene, current Console narration, and Monaco identify the same source action. No raw commands, duplicate replay narration, early writes, false visits, unevaluated operands, or generated-source highlights.
4. Frame-zero input is complete; no partial graph/tree/list construction is played as the algorithm. DP allocation precedes observable base-case writes. All sort bars and backtracking board cells remain present; explicit undo, identities, frontier, recursion, and dependency state reconstruct exactly.
5. One reducer-owned frame sequence supplies forward, backward, random seek, checkpoints, reset, speed changes, Console seeking, and source lookup. D3/CSS transitions cannot overwrite immediate seeks or introduce renderer history. Validate checkpoint-boundary equality with sequential replay, including empty-command frames.
6. UI appearance remains unchanged: existing layout, panels, styles, dimensions, labels slots, typography, colors, gradients, node/cell/bar/edge geometry. Approved role data can populate existing slots; no auxiliary panes, scalar chips, descriptive scene text, or `input: 0`. Browser overlap/fit failures block completion rather than justify an unapproved redesign.
7. Imports enforce version2, source/tab association, bounds and semantic validation before replacing accepted state. Version1 and malformed/oversized files leave existing source/trace intact. Embedded code never executes on import; changed source clears stale playback decoration.
8. Retired scene families, import-only mutations, catalog-specific states/matchers, and unreachable branches are removed end to end. Retained generic helpers have actual source/reconstruction consumers. Tests are retargeted, not kept alive by obsolete APIs.
9. `npm run typecheck`, `npm run lint`, `npm run format:check`, `npm test`, the reviewed new `npm run test:browser`, and `npm run build` all pass after implementation. No browser-pass claim is based solely on unit tests or screenshots; no new script is claimed to exist before it is added.
10. Final branch has exactly30 meaningful commits in the inspected chronological responsibility slots, truthful subjects, no fake empty commits, and a clean worktree. Original history has a recoverable backup; no remote rewrite occurs without separate authorization and an exact lease.

D1-D15 and ADRs 0001-0006 are accepted. On 2026-09-24 the user approved the consolidated technical contract: bounded source grammar, semantic/command vocabulary, scope restoration, half-open ranges, byte/depth limits, existing-style role mapping, default fixtures, and Playwright Chromium verification. These decisions are specified above rather than left for an implementation agent to choose.

The approved design is ready for a separately authorized implementation. Approval closes the documentation session only; it is not a claim that implementation or browser verification has occurred. No production edits, tests/dependency installation, commits, history rewriting, or pushes were authorized by this approval.

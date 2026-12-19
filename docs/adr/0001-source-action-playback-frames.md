# Step through source actions, not visualization commands

Status: accepted, 2026-09-24. The user chose option A in the architectural interview.

A logical playback frame represents one observed, meaningful source-level action. It may group multiple visual mutations explaining that action, but it must not combine separate source actions into a larger algorithmic task. This keeps the scene, narration, and existing Monaco playback decoration attributable to the same event without adding a second highlighting system.

For example, focus, operand emphasis, and comparison outcome can belong to one comparison frame. In a Dijkstra relaxation, a comparison, a distance assignment, a predecessor assignment, and a frontier insertion remain separate frames when they are separate source actions. Two actions on one physical line are still distinct; recursive calls and returns do not swallow the actions of nested invocations.

Grouping a whole multi-statement algorithm action would reduce step count but obscure which source operation caused each effect, so that alternative is rejected. The accepted model can produce narration-only frames with no scene mutation. Serialization and compatibility are settled separately by ADRs 0002 and 0006 and the approved technical design; this decision does not require arbitrary expression-level stepping. No implementation or Git-history change is authorized by this ADR.

# Build plan

Implement in this order. Each step ends with a green acceptance test and a usable CLI.

**M1 — Skeleton + S0.** Project scaffold, manifest.db, cache layer, `make new`, ingest and
align. *Accept:* a 10-min VO produces 90–160 beats, every second of audio covered, rerun
is byte-identical.

**M2 — S1/S2 with Claude.** Prompts in `prompts/`, windowed calls, pydantic validation,
retry on schema failure. *Accept:* plan covers every beat; `fill` distribution between
40–70% footage on a test script; two runs at temperature 0 differ in no field but ids.

**M3 — S3 sourcing.** yt-dlp search, filters, scoring, section download, cache. *Accept:*
≤5 sources for a 10-min script, warm rerun does zero network calls.

**M4 — S4/S5 selection.** PySceneDetect, window generation, frame sampling, Claude vision
scoring, greedy assignment with the share caps. *Accept:* no clip > 7.0s, no source over
35%, unassigned beats demote cleanly.

**M5 — The gate.** FastAPI + a single static page: clip list, looping previews, approve /
swap / demote / reject-source, resumable. *Accept:* kill mid-review, rerun, state intact.

**M6 — S6 stills + Ken Burns.** Provider chain, license capture, move computation.
*Accept:* every `still` beat resolves or the stage raises with the failing beat ids.

**M7 — Remotion composition.** Timeline emit, the five overlay components, transitions.
*Accept:* `timeline.json` renders; overlay timing matches spec to the frame.

**M8 — Render, QC, package.** *Accept:* end-to-end `make all` on a fresh 10-min script
produces a video that passes every QC assertion, plus description and attributions.

**M9 — `make verify`.** Replays a completed project from the manifest and diffs artifacts.
*Accept:* zero diffs on a project built the day before.

## Test corpus
Keep three scripts in `tests/scripts/`: one in the target niche, one abstract/conceptual
(hard to source footage for — should lean stills), one contemporary/tech (easy). Every
milestone runs against all three.

## Known failure modes to design against
- **Query drift**: Claude generalizes queries until they return travel vlogs. Mitigate by
  requiring at least one entity string verbatim in each query.
- **Compilation channels**: a single source that is itself stitched clips poisons variety.
  Filter by cut density in S3.
- **Beat starvation**: niche topics with no footage. The stills path must be able to carry
  100% of a script; test that explicitly.
- **Clock drift**: Remotion frames vs. ffmpeg timestamps. Everything downstream of S7 is
  in frames; convert once, at S7.

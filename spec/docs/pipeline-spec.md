# Pipeline spec

Nine stages. Each is `run(project: Project) -> Artifact`, idempotent, and writes exactly
one JSON artifact plus (optionally) files under `media/`.

---

## S0 — Ingest & align
**In:** `script.txt`, `vo.mp3` — **Out:** `artifacts/beats.json`

1. Transcribe `vo.mp3` with faster-whisper, `word_timestamps=True`.
2. Align the transcript to `script.txt` (needleman-wunsch on normalized tokens) so beat
   text is the *authored* wording, with timings from the *spoken* audio.
3. Segment into **beats**: sentence boundaries, then split any beat > 9s at the longest
   internal pause, merge any beat < 2.5s forward. Target 4–8s per beat.
4. Emit `total_duration`, `beats[]`, and a `checksum` of the VO file.

An 8–12 min VO yields roughly 90–160 beats. Every beat must be covered by stage 7 or the
build fails.

## S1 — Scene plan
**In:** `beats.json`, `profiles/<niche>.yaml` — **Out:** `artifacts/plan.json`

One Claude call per ~20-beat window (with 3 beats of overlap for continuity). For each
beat the model returns:

- `visual_intent` — one sentence describing what the viewer should see
- `fill`: `footage` | `still` | `either`
- `entities[]` — concrete nouns worth searching (objects, places, periods, people)
- `overlay`: `none` | `arrow` | `highlight` | `callout` | `lower_third`, with `overlay_text`
- `energy`: 0–1, drives cut rhythm downstream

Rules given to the model: prefer `still` where the beat names a specific artifact,
diagram, map, or number; prefer `footage` where the beat describes motion, process, or
scale; never two consecutive beats with the same overlay type.

## S2 — Query synthesis
**In:** `plan.json` — **Out:** `artifacts/queries.json`

Cluster beats into **source groups** (adjacent beats sharing entities). Per group emit
3–5 YouTube queries, ordered specific → general, plus 2–4 stills queries. Grouping is what
keeps the pipeline at **2–5 source videos** for the whole script rather than one per beat.

Cap: `max_sources: 5` (profile-configurable, floor 2).

## S3 — Source discovery
**In:** `queries.json` — **Out:** `artifacts/candidates.json`, `media/clips/raw/`

1. `yt-dlp "ytsearch20:<q>" --dump-json --flat-playlist` per query; dedupe by video id.
2. Hard filters: duration 60s–60min, height ≥ 1080, has no age gate, not a Short,
   not a livestream, upload date any.
3. Score: query rank, title/description entity overlap, resolution, view/like ratio,
   channel authority (subscriber count), license (CC-BY gets a bonus, never a
   requirement — see sourcing-policy).
4. Take the top `max_sources` **distinct** videos across all groups. Download only the
   ranges likely to matter using `yt-dlp --download-sections` where chapters exist,
   otherwise the full stream at 1080p, video-only (`-f bv*`) — audio is never fetched.

Record for each: id, url, title, channel, duration, license, fetched_at, sha256.

## S4 — Shot analysis
**In:** `candidates.json` — **Out:** `artifacts/shots.json`

PySceneDetect over each source. For every detected shot longer than 1.5s, emit candidate
**windows** of 3.0–7.0s (stride 2s, clamped inside the shot, never crossing a cut).
Drop windows that are: >60% static-black, heavily letterboxed, containing detected
on-screen faces held >2s in close-up (talking-head footage reads badly as B-roll), or
containing **any** burned-in third-party graphic: channel watermarks or bugs (persistent
logo in a corner across the shot), subscribe/like/comment/bell call-to-action overlays,
end-screen cards, lower thirds naming another channel, or captions belonging to another
producer. Detection is two-pass — a temporal-difference pass finds static pixel regions
held across the whole shot (bugs and watermarks), and Claude vision is asked per sampled
frame for `{has_watermark, has_cta, has_foreign_text}`. Any true flag rejects the window
outright; it is never cropped or blurred to rescue it.
Sample 3 frames per window as JPEGs into `cache/frames/`.

## S5 — Selection + **approval gate**
**In:** `shots.json`, `plan.json` — **Out:** `artifacts/selection.json`

1. For each beat with `fill != still`, ask Claude (vision) to score the top ~12 candidate
   windows against `visual_intent`, returning `{window_id, score 0–1, reason}`.
2. Greedy assign highest score first, subject to: no window reused, no source used for
   more than `max_clip_share` (default 35%) of total footage time, no two adjacent beats
   from the same source unless `energy < 0.3`.
3. Beats left below `min_score` (0.55) are demoted to `still`.
4. **Gate.** `make review` serves a page listing every proposed clip: beat text, looping
   preview, source, score, model reason. Actions: **approve**, **swap** (pick the next
   ranked window), **demote to still**, **reject source entirely** (re-runs assignment
   without it). Nothing renders until the whole set is approved. Decisions are written to
   `selection.json` with `decided_by: human` and a timestamp, so a rerun is unattended.

## S6 — Stills fill
**In:** `selection.json`, `plan.json` — **Out:** `artifacts/stills.json`, `media/stills/`

For every `still` beat: query Wikimedia Commons → Met Open Access → Openverse → Pexels,
in that order, first hit with width ≥ 2400px and a permissive license wins. Reject images
already used in this project. Store license + attribution with each. Every still gets a
Ken Burns move computed from its aspect vs. 16:9 and the beat's `energy`: slow push on
low energy, faster drift + slight scale on high.

## S7 — Compose
**In:** everything — **Out:** `artifacts/timeline.json`

Emits the Remotion timeline: an ordered list of segments, each
`{beat_id, start, duration, layer: clip|still, src, transform, overlays[], audio_duck}`.
Rules baked in here, not in the renderer:

- Segment boundaries snap to beat boundaries; never cut mid-word.
- Transitions: hard cut by default; 6-frame dissolve when two stills adjoin.
- Overlays enter 4 frames after the segment and clear 8 frames before it ends.
- Arrows animate along a bezier over 12 frames, then hold; highlights are a 2px accent
  rect that draws in; callouts are flush-left text on a 2px rule that wipes in.
- Assert: total timeline duration == VO duration ± 40ms, and no beat is uncovered.

## S8 — Render + package
**In:** `timeline.json` — **Out:** `out/`

1. `npx remotion render` at 1920×1080, 30fps, CRF 18.
2. ffmpeg: mux VO, `loudnorm I=-14 TP=-1.5 LRA=11`, music bed at -26 LUFS ducked -9dB
   under speech.
3. QC gate (hard fail): duration match, no clip > 7.00s, no frame run of pure black > 8
   frames, mean luma in range, audio present on both channels.
4. Package: `final.mp4`, `chapters.txt` from plan section headers, `attributions.csv`,
   and `description.md` with the credit block pre-formatted for the YouTube box.

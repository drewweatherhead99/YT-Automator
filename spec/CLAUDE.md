# CLAUDE.md — Reelforge

Autonomous long-form video assembler. Input: a finished ElevenLabs VO track + its script.
Output: a rendered 16:9 YouTube video (8–12 min) cut from sourced footage and stills,
with animated overlays, plus an attribution/description package.

## Non-negotiable rules

1. **Every stage is a pure function of its inputs + a manifest entry.** Same inputs → same
   outputs. No stage may reach for network data it did not record in the manifest.
2. **Never re-download.** All remote fetches go through `cache/` keyed by SHA-256 of the
   canonical request. A rerun with a warm cache must be network-free.
3. **7.00 seconds is a hard ceiling** on any third-party video clip. Enforced in code
   (`assert dur <= 7.0`), not by convention. See `docs/sourcing-policy.md`.
4. **No borrowed branding reaches the render.** Any window carrying a channel watermark,
   bug, or a subscribe/like/comment/bell call-to-action is rejected outright — never
   cropped or blurred to salvage. See `docs/sourcing-policy.md`.
5. **Source audio is always stripped.** The only audio in the render is the VO plus
   licensed music/SFX from `assets/audio/`.
6. **One human gate**, at clip selection (stage 5). Everything before and after is
   unattended. The gate must be resumable: killing the process and rerunning picks up
   the same pending selection set.
7. **Niche-agnostic.** No armor/weapons vocabulary in code. Domain knowledge lives in
   `profiles/<niche>.yaml` only.
8. **Fail loud, fail early.** A stage that cannot meet its contract raises; it does not
   emit a degraded artifact. Coverage gaps are filled by the stills path, not by silence.

## Commands

```
make new SLUG=cataphract-armor      # scaffold projects/<slug>/ from script.txt + vo.mp3
make plan SLUG=...                  # stages 1–3
make source SLUG=...                # stages 4–5, stops at the gate
make review SLUG=...                # opens the local approval UI on :7331
make build SLUG=...                 # stages 6–8, renders final.mp4
make all SLUG=...                   # plan → source → (gate) → build
make verify SLUG=...                # replay determinism check against manifest
```

## Stack (pinned in requirements.txt / package.json)

| Job | Tool | Why |
| --- | --- | --- |
| Orchestration | Python 3.11 + `prefect`-free plain CLI | fewer moving parts; stages are functions |
| VO alignment | `faster-whisper` (large-v3, word_timestamps) | word-level beat map from the VO itself |
| Search + fetch | `yt-dlp` | search, metadata, license field, section download |
| Shot detection | `PySceneDetect` (ContentDetector) | finds cuttable windows inside a source |
| Relevance | Claude (`claude-sonnet-4-5`), vision on sampled frames | scores frames against the beat's text |
| Stills | Wikimedia Commons, Openverse, Met Open Access, Pexels | PD/CC-first, high-res, good for historical niches |
| Composition | **Remotion** (React/TS) | deterministic frame rendering; overlays are components |
| Muxing / audio | `ffmpeg` | trims, loudnorm, final mux |
| State | SQLite (`manifest.db`) + JSON artifacts per stage | inspectable, diffable, resumable |

Remotion is the composition layer because overlays (arrows, highlights, callouts) are the
hard part and they are trivial as React components with `useCurrentFrame()`. ffmpeg does
the trimming and the final audio pass; Remotion does not touch the VO.

## Repo layout

```
reelforge/
  CLAUDE.md
  Makefile
  docs/
    pipeline-spec.md        # stage-by-stage contracts  ← read before writing any stage
    schemas.md              # the JSON artifacts, field by field
    sourcing-policy.md      # the 7s rule, licensing, attribution
    build-plan.md           # implementation order + acceptance tests
  reelforge/
    cli.py
    stages/
      s0_ingest.py  s1_plan.py  s2_query.py  s3_source.py
      s4_shots.py   s5_select.py s6_stills.py s7_compose.py s8_render.py
    services/
      claude.py  youtube.py  stills.py  cache.py  manifest.py  ffmpeg.py
    review/                 # FastAPI + static UI for the approval gate
  remotion/
    src/Root.tsx  src/Video.tsx
    src/overlays/{Arrow,Highlight,Callout,KenBurns,LowerThird}.tsx
    src/timeline.ts         # reads timeline.json emitted by s7
  profiles/
    default.yaml  ancient-arms.yaml
  projects/<slug>/
    script.txt vo.mp3
    artifacts/{beats,plan,queries,candidates,selection,stills,timeline}.json
    media/{clips,stills}/
    out/{final.mp4,description.md,chapters.txt,attributions.csv}
  cache/
  manifest.db
```

## Style

- Python: type hints everywhere, `pydantic` models for every artifact, `ruff` clean.
- No stage writes to another stage's directory. Communicate through artifacts only.
- Every network call logs `{url, sha, bytes, cache_hit}` to the manifest.
- Prompts live in `reelforge/prompts/*.md`, never inline in Python.

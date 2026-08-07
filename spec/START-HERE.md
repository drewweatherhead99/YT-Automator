# Start here

## 1. Prerequisites (install before you open Claude Code)

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install yt-dlp faster-whisper scenedetect[opencv] pydantic anthropic \
            fastapi uvicorn pillow numpy typer ruff pytest
brew install ffmpeg          # or apt install ffmpeg
node -v                      # need 18+ for Remotion
```

Environment variables (`.env`, gitignored):

```
ANTHROPIC_API_KEY=...
PEXELS_API_KEY=...           # optional, last-resort stills provider
```

No YouTube Data API key is required — yt-dlp handles search and metadata. Add one later
only if you hit scraping instability; the interface in `services/youtube.py` is written so
either backend drops in.

## 2. Lay out the repo

```bash
mkdir reelforge && cd reelforge && git init
# copy this package in:
cp /path/to/spec/CLAUDE.md .
cp -r /path/to/spec/docs .
```

`CLAUDE.md` must sit at the repo root — Claude Code reads it automatically on every turn.

## 3. The kickoff prompt

Open Claude Code in `reelforge/` and paste this verbatim:

> Read CLAUDE.md, then docs/pipeline-spec.md, docs/schemas.md, docs/sourcing-policy.md
> and docs/build-plan.md in full before writing any code.
>
> We are implementing M1 only: the repo skeleton and stage S0. That means the package
> layout from CLAUDE.md, the SQLite manifest, the content-addressed cache in
> services/cache.py, the `make new` scaffold command, and s0_ingest.py with its pydantic
> models.
>
> Do not write S1 through S8, do not stub them, do not create their files. When M1's
> acceptance test in docs/build-plan.md passes, stop and report.
>
> Before you write anything, restate the S0 contract in your own words and tell me the
> three decisions you are making that the spec does not pin down.

That last paragraph matters more than it looks. It surfaces the places where the spec is
ambiguous while they are still cheap to correct.

## 4. Advancing a milestone

One milestone per session, same shape every time:

> M1 is green. Read docs/build-plan.md and implement M<n> only. Do not touch stages
> outside it. Restate the contract and your open decisions first.

Start a fresh Claude Code session per milestone. Long sessions drift, and the specs are
written to be re-read cheaply.

## 5. Where you will need to intervene

- **M2, prompt quality.** The scene-planning prompt is the single highest-leverage file in
  the repo. Expect to iterate on `prompts/plan.md` by hand against real scripts. Claude
  Code will write a working first draft; it will not write a good one.
- **M4, thresholds.** `min_score`, the 35% share cap and the watermark-rejection rate are
  guesses until you have run three real scripts. Tune them yourself, then hard-code them.
- **M5, the review UI.** The only piece you will use daily. Ask for it plain and fast —
  keyboard-driven, J/K to move, A to approve, S to swap — not pretty.

## 6. First real run

Use a script you have already published, so you can compare the machine's cut against
your own. Put `script.txt` and `vo.mp3` in `projects/<slug>/` and run `make all`.
Budget an afternoon for the first one; steady state is roughly 20–40 minutes of unattended
compute plus 10 minutes at the gate.

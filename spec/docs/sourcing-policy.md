# Sourcing policy

The posture is **fair-use commentary**: short excerpts used to illustrate a narrated,
original script. That posture only holds if the pipeline enforces it mechanically.

## Hard limits (enforced in code, tested)

| Rule | Value | Enforced in |
| --- | --- | --- |
| Max duration of any third-party clip | **7.00s** | s5, s7, s8 QC |
| Max share of runtime from one source | 35% | s5 assignment |
| Max total third-party footage share | 55% of runtime | s5, QC |
| Source audio | always discarded (`-f bv*`) | s3 |
| Music from a source video | never used | s3 |
| Overlay/commentary present over clip | required when clip > 5s | s7 |
| Channel watermark / bug in frame | **rejects the window** | s4, s5 |
| Subscribe / like / comment / bell CTA in frame | **rejects the window** | s4, s5 |

## No borrowed branding on screen

A window is rejected — not cropped, not blurred, not zoomed past — if it carries any of:

- a channel watermark, bug or persistent corner logo;
- a call-to-action overlay of any kind (subscribe, like, comment, ring the bell, "link in
  description", social handles, Patreon/membership plugs);
- an end-screen card, subscribe button animation, or next-video thumbnail;
- a lower third or caption naming another channel, host or producer;
- burned-in subtitles belonging to the source.

Two detectors run in series: a temporal-difference pass flags pixel regions that stay
identical across an entire shot, which is what a bug or watermark looks like; then Claude
vision answers `{has_watermark, has_cta, has_foreign_text}` per sampled frame. Either one
firing removes the window from the pool before scoring. If a source's windows are rejected
at a rate above 40%, the whole source is dropped and S3 promotes the next-ranked
candidate.

## Preference order for footage
1. Explicit Creative Commons (`yt-dlp` `license` field) — no limits beyond attribution.
2. Standard YouTube license — excerpt under the limits above, credited.
3. If a group cannot be filled inside the limits, demote its beats to stills. Never
   stretch a clip past 7s to close a gap.

## Stills
Public-domain and permissive only: Wikimedia Commons, Met Open Access, Openverse
(filtered to CC0/BY/BY-SA), Pexels. Anything without a machine-readable license is
skipped. Attribution is captured at fetch time, not reconstructed later.

## Outputs
`attributions.csv` lists every asset: type, source id, url, license, in-video timecode.
`description.md` renders the same list as a credit block. Both are produced even when the
credit is not strictly required — it costs nothing and it is the record if a claim lands.

## What the pipeline will not do
Reupload a contiguous passage of someone else's video, use a source as the primary visual
spine, source from channels whose content is itself a compilation of third-party clips
(detected by `shots` density > 1 cut/2s across the whole video), or bypass the 7s cap
by chaining adjacent windows from the same source.

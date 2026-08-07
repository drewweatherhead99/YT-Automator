# Artifact schemas

All artifacts are JSON, pydantic-validated on read and write, and carry
`{"schema": "<name>@1", "project": "<slug>", "created_at": "<iso>", "inputs_sha": "..."}`.

## beats.json
```json
{"total_duration": 612.4,
 "beats": [{"id": "b0007", "start": 41.2, "end": 46.9, "text": "Lamellar plates were laced, not riveted.", "words": [["Lamellar", 41.2, 41.8]]}]}
```

## plan.json
```json
{"sections": [{"id": "s2", "title": "Construction", "beat_range": ["b0005","b0018"]}],
 "beats": [{"id": "b0007", "visual_intent": "Close view of overlapping plates joined by cord",
            "fill": "still", "entities": ["lamellar armor","leather lacing"],
            "overlay": "highlight", "overlay_text": "laced, not riveted", "energy": 0.4}]}
```

## queries.json
```json
{"groups": [{"id": "g1", "beats": ["b0005","b0006","b0007"],
             "video_queries": ["lamellar armor construction close up"],
             "still_queries": ["lamellar armour Metropolitan Museum"]}]}
```

## candidates.json
```json
{"sources": [{"id": "yt:AbC123", "url": "...", "title": "...", "channel": "...",
              "duration": 843, "height": 2160, "license": "youtube", "score": 0.81,
              "sha256": "...", "path": "media/clips/raw/AbC123.mp4", "fetched_at": "..."}]}
```

## shots.json
```json
{"windows": [{"id": "w0142", "source": "yt:AbC123", "start": 214.0, "duration": 6.4,
              "frames": ["cache/frames/w0142_0.jpg"], "flags": []}]}
```

## selection.json
```json
{"gate": {"state": "approved", "decided_by": "human", "at": "2026-08-07T14:02:11Z"},
 "assignments": [{"beat": "b0011", "window": "w0142", "score": 0.78,
                  "reason": "Overlapping plates clearly visible, no on-screen text",
                  "action": "approve", "clip": "media/clips/b0011.mp4"}]}
```

## stills.json
```json
{"stills": [{"beat": "b0007", "src": "media/stills/b0007.jpg", "provider": "wikimedia",
             "license": "CC BY-SA 4.0", "attribution": "…", "page": "https://…",
             "ken_burns": {"from": [1.0,0.5,0.5], "to": [1.12,0.46,0.52], "ease": "inOut"}}]}
```

## timeline.json
```json
{"fps": 30, "width": 1920, "height": 1080, "duration_frames": 18372,
 "segments": [{"beat": "b0011", "from": 1236, "durationInFrames": 192, "layer": "clip",
               "src": "media/clips/b0011.mp4",
               "overlays": [{"type": "arrow", "from": [0.22,0.71], "to": [0.48,0.44],
                             "enterFrame": 4, "holdFrames": 140}]}]}
```

# Workflow — Raw to Output Pipeline
Tools: ffmpeg/ffprobe, HyperFrames (HTML/CSS/GSAP compositions), faster-whisper-like transcription. Local-first; install/paid only with approval. [RULE]

1. **Probe** raw+references (ffprobe / hyperframes measure). Confirm export target.
2. **Transcribe** word timestamps; build caption JSON + cut list (silence >0.35s, fillers).
3. **Rough cut** ffmpeg trims/concat, J/L cuts where natural; first word <0.2s; verify lip-sync.
4. **Reframe/grade** 1080×1920 face-aware crop, warm natural grade (color-framing.md).
5. **Build composition** HyperFrames index + compositions/*.html in temp project dir; check registry blocks before hand-coding.
6. **Captions** per caption-system.md; keyword/color per beat; sync ±80ms.
7. **Resets/graphics** B-roll/cards/icons/charts/numbers per motion-graphics.md; punch-ins.
8. **Sound** dialogue polish → music duck (sidechain) → SFX on hits → loudnorm target.
9. **Render** hyperframes check --json, render MP4 (--workers 1 if memory-tight), faststart.
10. **Inspect + QC** workflows/qc.md; fix → re-render loop until pass.
11. **Deliver** versioned MP4 to Edited Videos/ + delivery note. Never overwrite raw/examples.

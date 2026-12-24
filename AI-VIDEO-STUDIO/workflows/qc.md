# Workflow — QC (all must pass, honestly)
Run on rendered MP4, inspect actual frames (snapshot/ffmpeg extracts): first, hook, each reset, longest caption, CTA, end.
- [ ] Captions: spelling/names/numbers exact, sync ±80ms, contrast, no clipping/overlap, face/UI clear
- [ ] Audio: lip-sync, SFX on hits, ducking smooth, no clipping, −14..−15.5 LUFS, TP <−1 dBTP (ebur128)
- [ ] Video: 1080×1920, 30fps (or justified), H.264/AAC via ffprobe, no unintended black frames (blackdetect), no frozen/premature cuts
- [ ] Motion: easing clean, graphics readable ≥1.2s, charts/data true, safe zones respected
- [ ] Story: hook paid off, CTA clear ≥2s, no misrepresentation, rights/licenses logged
Fail → fix root cause, re-render, re-check failed + adjacent items. Report numbers, not vibes.

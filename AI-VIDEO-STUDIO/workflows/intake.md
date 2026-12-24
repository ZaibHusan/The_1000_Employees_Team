# Workflow — Intake
1. Inventory `Raw Footage/` + brief: ffprobe each file (res/fps/duration/codecs/audio), note orientation, face/UI, noise.
2. Classify job → template (brain/decision-rules.md). Note client brand/CTA/claims/rights constraints; missing CTA → default soft CTA, flag it.
3. Transcribe word-level (faster-whisper-like; vad_filter, beam 1 fast pass). Extract: hook candidate, beats, list items, numbers, CTA line, filler/stumble map.
4. Asset plan: B-roll/icons/charts needed per concrete noun; authorized sources only, log licenses. No asset → icon/card/speaker punch-in, don't fake.
5. Write edit plan (beats with timecodes, caption keywords, resets, SFX) before building. Keep plan with project working files.
Gate: checklists/intake-checklist.md complete or blockers flagged.

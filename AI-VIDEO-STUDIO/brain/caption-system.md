# Caption System

## Hierarchy [EVIDENCE]
- Position: chest/torso height, centered, clear of mouth/face/hands. Not bottom-third default.
  - [DEFAULT] Baseline Y ≈ 58–68% of frame height for standing; 62–72% seated — adjust to torso, verify on frames.
- Two voices: small white lead-in/support words + large keyword (colored bold or script for numbers/emotion).
  - [DEFAULT] Support ≈ 42–54px @1080w, keyword ≈ 84–130px, keyword 1.8–2.5× support. Stroke/shadow for contrast on any bg.
- Semantic keyword color: red is the house default for emphasis/pain/urgency; yellow for FAQ/eligibility/attention; cyan for retail/tech; dark navy/black for restrained finance; green only for gain/yes/result. Adapt one accent per client/topic and keep it consistent.
- Max [DEFAULT]: 2 lines, ≤5 support words + 1 keyword per card; card lives exactly on spoken words (word-level Whisper timing, ±80ms).

## Timing/animation [DEFAULT]
- In: pop/scale 96→100% + fade, 120–180ms, ease-out. Out: fade/slide 100–150ms. No bounce loops.
- Progressive reveal optional: upcoming words dimmed, spoken word full contrast.
- Keyword lands on stressed syllable, not before (no spoiler >150ms early).

## Accuracy [RULE]
- Spell names/numbers/units exactly; verify against transcript + raw audio. Numbers as digits when spoken as figures (30, $5k) [EVIDENCE pattern].
- No clipped/off-screen text; title-safe 80%, action-safe 90%. Check longest card on rendered frame.
- If B-roll full-screen: captions move to lower-center safe band, same hierarchy [EVIDENCE trading].

## Build notes
HyperFrames/ASS/libass or HTML overlay; keep caption JSON (word,start,end,keyword,color) as editable source. Burn-in for delivery unless client asks sidecar.

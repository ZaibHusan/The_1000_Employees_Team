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

## V2 — archetype caption systems (reference-39) [EVIDENCE]
Pick ONE per video, never mix. Premium default: 2-4 sentence-case support words + keyword
2.5-4x, one accent, words build on spoken beats (fade + 4-8px rise / scale .92->1, 120-200ms)
and hold as completed phrase; keyword slight overshoot. ALL-CAPS full-width support = subtitles.
| Archetype | Style | Position | Keyword |
|---|---|---|---|
| Premium talking head/podcast | sentence-case support, bold keyword | chest/waist 55-68% | one accent |
| Owner Portfolio signature | small white support + large keyword | chest/waist | semantic within accent lock |
| Polished fashion UGC | small support + oversized keyword | hip/waist | size only |
| Native UGC testimonial | white on black pill, phrases | lower-third raised above UI | none |
| Founder/craft/drop | lead-in + large serif keyword | lower-center | brand color |
| Benefit selfie | small plain lowercase | lower-third raised | none |
| Brand event/offer | elegant serif build | upper/center | serif/size |
| Consumable hero | small italic | bottom raised | label color |
| Direct-response worn product | bold uppercase | on product mid-frame | yellow/accent |
| Organic UGC | tiny dark pill 1-3 words | chest | gesture, not type |
| Subject fills lower frame | highlight-box type | top third | black on accent block |
| Testimonial short | phrase chunks on highlight bar | chest ~60-65% | bar = accent |
Density cap <=5 words; numbers/names/lists become graphic objects, not caption text.

# Sound Design

## Standard [RULE from AGENTS.md]
- Dialogue first: highpass ~80Hz, presence EQ, gentle compression, denoise if needed.
- Music bed subject-adaptive, sidechain-ducked under speech; breathes in pauses, never masks words.
- SFX frame-accurate on visual hits only: pop on badge/keyword, whoosh on reset, tick on counter/chart, slash on strikethrough, chime on yes/confirmation.
- Loudness −14 to −15.5 LUFS integrated, true peak < −1.0 dBTP, AAC 48kHz stereo ≥192kbps. Verify ebur128/volumedetect.

## Defaults [DEFAULT]
- Music ≈ −22 to −28 LUFS under voice (duck −8 to −12dB on speech); intro/outro may rise +3dB when no speech.
- SFX density: finance 1 per reset/number; FAQ sparse (badge/CTA only); promo on offer/CTA hits.
- Tempo: energetic 110–125 BPM finance/promo; calm 80–100 BPM trust/FAQ. Match cuts to beat only if natural.
- Strategic dip/silence 0.3–0.6s before closing line/CTA.

## Never
Clipping, pumping ducking, SFX on every caption word, copyrighted music without license, music louder than voice intelligibility.

## Portfolio loudness evidence
Measured integrated loudness ranged about -24.0 to -7.9 LUFS across finals, with several true peaks at/above 0 dBTP. This inconsistency/clipping is **not** the target. Normalize every delivery to the studio standard above and report measured LUFS/TP in QC.

## V2 — reference audio evidence
Full references cluster -14 to -15 LUFS with continuous bed and zero silence >0.25-0.35s.
Targets: talking head/DTC -14 to -14.5 LUFS LRA 2-4; podcast -14 to -14.5 LRA 4-6 (keep
dynamics); testimonial/brand -14 to -16. TP always <= -1.0 dBTP — reference peaks over 0 and
quiet outliers (-18 to -20 LUFS) are defects. SFX only on graphic resets/keyword hits/reveals;
music ducked under voice; deliberate level drop only into CTA/end card. Category layers:
restaurant sizzle/ASMR, automotive engine/impact, consumable open/pour ritual.

# Clips Report

Source: input/YTSave.to_YouTube_Media_CpifZ0Ib0n0_Disappear-And-Come-Back-Unrecognizable-In-3-Months_001_1440p.mp4 (duration 00:10:35.76, 2560x1440, 23.976 fps)
Transcription: faster-whisper medium int8, language en, 2,439 words (`output/transcript.json`)
Clips: 2 (top 2 requested; both scored 8.8, above the 7.0 threshold)

| Clip | Start | End | Length | Score | Hook | Payoff | Stands alone | Ending | Hook title |
|---|---|---|---|---|---|---|---|---|---|
| clip1.mp4 | 00:05:40.86 | 00:06:30.62 | 49.8 s | 8.8 | 9 | 9 | 8 | 9 | "I Was 240 Pounds. Then I Ran a Marathon." |
| clip2.mp4 | 00:06:39.25 | 00:07:31.32 | 52.1 s | 8.8 | 9 | 8 | 9 | 9 | "Why Millionaires Don't Start 5 Businesses at Once" |

## clip1.mp4: "I Was 240 Pounds. Then I Ran a Marathon."
- **Time:** 00:05:40.86 → 00:06:30.62 (49.8 s)
- **Score:** 8.8 (hook 9, payoff 9, stands alone 8, ending 9)
- **Reason:** Opens on a raw confession (240 lb, "damn near obese") and builds to a real result: he commits to a marathon and runs it. It closes on a clear lesson: if you're undisciplined in the gym or with your diet, you'll be undisciplined with work.
- **Opening line:** "I was 240 freaking pounds if you look back at some of my old videos…"
- **Closing line:** "…you're going to be undisciplined with work."
- **Reframe (v2, re-rendered):** per-frame face tracking on all 1,194 frames, smoothed per shot (4 shots, cuts at 2.6 s, 5.1 s, 10.27 s). Photo and trading-screen shots are locked; desk and sauna shots use a slow zero-lag follow (max 72 source px/s, ≤3 px per frame). On the trading screen (2.6–5.1 s) the small webcam window is framed in the centre over a blurred fill, so his face stays in view. The dog's face (detected at 9.0 s) is rejected as an outlier.

## clip2.mp4: "Why Millionaires Don't Start 5 Businesses at Once"
- **Time:** 00:06:39.25 → 00:07:31.32 (52.1 s)
- **Score:** 8.8 (hook 9, payoff 8, stands alone 9, ending 9)
- **Reason:** Opens by challenging a popular belief (millionaires have five income streams). It names the trap viewers recognise (drop shipping, trading, real estate and TikTok Shop all at once) and ends on one clear rule: pick one thing and give it 100% of your energy. It needs no context from the rest of the video.
- **Opening line:** "When people say that millionaires have five different income streams…"
- **Closing line:** "…that is going to be what you put 100% of your energy into."
- **Reframe:** dynamic face tracking (face found in 202/261 sampled frames; the full-screen text graphic near the end ("TikTok Shop… your energy") has no face, so the crop holds the last face position there)

## Runners-up (not rendered)
| Window | Score | Why it lost |
|---|---|---|
| 00:07:35–00:08:19 "I actually paid over $100,000 for mentorships…" | 8.3 | Strong hook, softer ending |
| 00:03:03–00:03:52 Weed tolerance break → "replace bad habits with good habits" | 8.0 | Opens on a weaker "Now something for me…" |
| 00:04:41–00:05:16 College reputation → "I got up and I fucking moved" | 7.8 | Needs some context about the move |

## Checks (step 4c)
| Clip | Video | Audio | Duration | Loudness | True peak |
|---|---|---|---|---|---|
| clip1.mp4 | h264 High, 1080x1920, 30 fps, yuv420p | AAC LC 48 kHz stereo | 49.83 s | -14.0 LUFS | -1.3 dBTP |
| clip2.mp4 | h264 High, 1080x1920, 30 fps, yuv420p | AAC LC 48 kHz stereo | 52.13 s | -14.2 LUFS | -1.4 dBTP |

## Notes
- The source has background music, so cut points were placed in measured audio dips (about -35 to -40 dB) between words, not only on Whisper timestamps. No word is clipped at either edge.
- Loudnorm's true-peak target was set to -1.5 dBTP instead of -1. At -1, AAC encoding overshoot left the clips at -0.9 / -0.8 dBTP, which failed the ≤ -1 dBTP check.
- Face detection uses OpenCV YuNet. OpenCV 5 removed the Haar detector, so the YuNet model file (230 KB, from OpenCV's model zoo) was downloaded.

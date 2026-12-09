# Clipping Instructions

How a long video gets turned into short vertical clips. Each step lists what happens, the commands used, and what it produces.

```
input/<video>.mp4
   │
   ├─ 1. Tool check ─────────── ffmpeg, faster-whisper (ask before installing)
   ├─ 2. Transcription ──────── output/transcript.json (word-level timestamps)
   ├─ 3. Moment scoring ─────── candidate 30–60 s windows, scored 1–10
   ├─ 4. Render ─────────────── 1080x1920, 30 fps, H.264, AAC at -14 LUFS, face centered
   ├─ 5. Naming ─────────────── output/clips/clip1.mp4, clip2.mp4, …
   └─ 6. Report ─────────────── output/clips_report.md
```

Folder layout (relative to this folder):

```
input/                  source video (one long video)
output/
  transcript.json
  clips_report.md
  clips/
    clip1.mp4
    clip2.mp4
    ...
  work/                 temporary files (audio extract, face tracks); safe to delete
```

---

## 1. Tools

| Tool | Used for | Notes |
|---|---|---|
| `ffmpeg` / `ffprobe` | probing, audio extraction, cutting, cropping, scaling, encoding, loudness normalization | required |
| `faster-whisper` (Python) | transcription with word-level timestamps | preferred |
| `whisper.cpp` (`whisper-cli`) | same, as a fallback | used only if faster-whisper can't be installed |
| `opencv-python-headless` | face detection for the vertical reframe | needed for step 4 |

### Check what's installed

```bash
command -v ffmpeg ffprobe
ffmpeg -version | head -1
python3 -c "import faster_whisper; print('faster-whisper', faster_whisper.__version__)"
command -v whisper-cli
python3 -c "import cv2; print('opencv', cv2.__version__)"
```

### Install rule

**Nothing gets installed without asking you first.** If something is missing, I stop and tell you:

- what is missing,
- the exact command I'd run (for example `pip install faster-whisper opencv-python-headless`),
- what it downloads (faster-whisper also downloads model weights the first time it runs: about 0.5 GB for `small`, 1.5 GB for `medium` and 3 GB for `large-v3`).

Then I wait for your answer.

Status when this file was written: `ffmpeg` and `ffprobe` are installed. `faster-whisper`, `whisper.cpp` and OpenCV are not.

---

## 2. Transcription

1. **Find the source.** Take the single video file in `input/`. If there are none, or more than one, stop and ask.
2. **Probe it.** Record the duration, resolution, frame rate and audio streams:
   ```bash
   ffprobe -v error -show_entries format=duration:stream=index,codec_type,width,height,r_frame_rate \
     -of json "input/<video>.mp4"
   ```
3. **Extract the audio** as 16 kHz mono WAV, which speeds up transcription:
   ```bash
   mkdir -p output/work
   ffmpeg -y -i "input/<video>.mp4" -vn -ac 1 -ar 16000 -c:a pcm_s16le output/work/audio.wav
   ```
4. **Transcribe with word timestamps** (faster-whisper, CPU, int8):
   ```python
   from faster_whisper import WhisperModel
   model = WhisperModel("medium", device="cpu", compute_type="int8")
   segments, info = model.transcribe(
       "output/work/audio.wav",
       word_timestamps=True,
       vad_filter=True,               # skip long silences
       beam_size=5,
   )
   ```
   - Model: `medium` by default, a good balance of speed and accuracy on CPU. Use `large-v3` if accuracy matters more than time, or `small` for a quick pass.
   - Language: auto-detected and recorded in the JSON.
   - Fallback with whisper.cpp: `whisper-cli -m models/ggml-medium.bin -f output/work/audio.wav -ojf -ml 1`, which writes full JSON with per-token timestamps. The result is then converted to the same schema as below.
5. **Save `output/transcript.json`** with this schema:
   ```json
   {
     "source": "input/<video>.mp4",
     "duration": 1234.56,
     "language": "en",
     "model": "faster-whisper medium int8",
     "segments": [
       {
         "id": 0,
         "start": 0.00,
         "end": 4.82,
         "text": "If you disappear for three months...",
         "words": [
           { "word": "If", "start": 0.00, "end": 0.18, "probability": 0.98 },
           { "word": "you", "start": 0.18, "end": 0.31, "probability": 0.99 }
         ]
       }
     ]
   }
   ```
   All times are in seconds from the start of the source video.
6. **Sanity check.** Confirm that the last word ends within a few seconds of the video's duration, and that word timestamps never go backwards.

---

## 3. Moment scoring

### 3a. Build candidate moments

1. **Split into sentences** using the word list. A sentence ends at a word ending in `.`, `?` or `!`, or at a pause of 0.6 s or more between words.
2. **Generate candidate windows.** Each window starts at a sentence start and ends at a sentence end, with a length between **30 and 60 seconds**. Windows that start mid-sentence or end mid-sentence are never generated.
3. **Pad the edges.** Each cut starts 0.15 s before the first word and ends 0.30 s after the last word, without running into the next word. This avoids clipped breaths and cut-off syllables.

### 3b. Score each candidate (1–10 per criterion)

I read each candidate's transcript text (plus a few sentences of context on both sides) and score it on four criteria:

| # | Criterion | 10 looks like | 1 looks like |
|---|---|---|---|
| H | **Hook (first 3 s).** A bold claim, question or surprise | "Nobody tells you this, but you can change your whole life in 90 days." | "So, um, yeah, moving on to the next thing..." |
| P | **Payoff.** A laugh, shock, strong opinion or useful lesson | A clear, specific lesson or punchline lands before the end | Builds up and never delivers |
| S | **Stands alone.** Makes sense without the rest of the video | No unexplained "he", "that thing" or "like I said earlier" | Depends on earlier context to make sense |
| E | **Clean ending.** No cut mid-sentence | Ends on a complete, final-sounding sentence | Ends on "and then..." or mid-thought |

**Overall score** = the average of H, P, S and E, rounded to one decimal place.

**Hard rules:**

- Length must be between 30.0 and 60.0 s. Anything outside that range is discarded.
- Any criterion scoring below 5 means the candidate is discarded, however high the average.
- The hook must be inside the first 3 s of the clip. If the best line comes at second 8, the window moves so the clip starts on that line, if it can still end cleanly within 30–60 s.

### 3c. Pick the final clips

1. Sort the candidates by overall score.
2. Select greedily, top-down, and skip any candidate that overlaps an already selected clip by more than 5 s.
3. Keep clips scoring **7.0 or higher**, up to **10 clips** by default. Tell me if you want a different threshold or count.
4. Number the clips in **score order** (clip1 is the best), not timeline order.

---

## 4. Output spec and render

| Property | Value |
|---|---|
| Resolution | 1080x1920 (9:16 vertical) |
| Frame rate | 30 fps (constant) |
| Video | H.264 (`libx264`), High profile, `yuv420p`, CRF 18, preset `slow` |
| Audio | AAC, 48 kHz, stereo, 192 kb/s |
| Loudness | Integrated -14 LUFS, true peak -1 dBTP (two-pass `loudnorm`) |
| Container | MP4 with `+faststart` |
| Captions | **None yet** |

### 4a. Reframe: keep the speaker's face centered

The source is horizontal (for example 2560x1440). A 9:16 crop is cut from the full height (crop width = height × 9/16, so 810 px wide for 1440p) and then scaled to 1080x1920.

1. **Detect faces.** For each clip, sample frames at 5 fps with ffmpeg and run an OpenCV face detector (DNN/YuNet, or a Haar cascade as a fallback) on each one.
2. **Pick the speaker.** If there are several faces, use the largest one, which is usually the closest and the one talking. Frames with no face carry the last known position forward.
3. **Smooth the motion.** Apply a moving average of about 1 s, plus a dead zone: the crop only moves if the face drifts more than 5% of the frame width from center. This prevents jitter.
4. **Clamp the crop.** `x` stays between `0` and `source_width - crop_width`, so the crop never leaves the frame.
5. **Apply the crop.**
   - If the face barely moves during the clip (range under 10% of the frame width), use a static crop at the median face position.
   - Otherwise, write the smoothed x-positions to an ffmpeg `sendcmd` file that updates the `crop` filter's `x` over time.
6. **Fallback.** If no face is found in the whole clip, use a centered crop and note it in the report.

### 4b. Render each clip

Loudness normalization runs in two passes. Pass 1 measures the clip:

```bash
ffmpeg -ss <start> -to <end> -i "input/<video>.mp4" -vn \
  -af loudnorm=I=-14:TP=-1:LRA=11:print_format=json -f null -
```

Pass 2 encodes, using the measured values from pass 1:

```bash
ffmpeg -y -ss <start> -to <end> -i "input/<video>.mp4" \
  -vf "crop=<cw>:<ch>:<x>:0,scale=1080:1920:flags=lanczos,setsar=1,fps=30" \
  -af "loudnorm=I=-14:TP=-1:LRA=11:measured_I=<..>:measured_TP=<..>:measured_LRA=<..>:measured_thresh=<..>:offset=<..>:linear=true,aresample=48000" \
  -c:v libx264 -profile:v high -pix_fmt yuv420p -preset slow -crf 18 \
  -c:a aac -b:a 192k -ac 2 \
  -movflags +faststart \
  output/clips/clipN.mp4
```

For moving crops, the `crop` filter is preceded by `sendcmd=f=output/work/clipN_crop.txt`. Putting `-ss` before `-i` gives fast seeking, and because the clip is re-encoded, the cut is still frame-accurate.

### 4c. Verify each output

```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,sample_rate \
  -show_entries format=duration -of compact output/clips/clipN.mp4
ffmpeg -i output/clips/clipN.mp4 -af ebur128=peak=true -f null - 2>&1 | tail -12
```

Each clip passes if:

- it is h264 1080x1920 at 30/1 fps, with AAC audio at 48000 Hz,
- its duration is between 30 and 60 s,
- its integrated loudness is -14 ± 1 LUFS and its true peak is at or below -1 dBTP.

I also check one frame from the start, middle and end of each clip, to confirm the face is centered.

---

## 5. Naming

- Clips are saved as `output/clips/clip1.mp4`, `output/clips/clip2.mp4`, `output/clips/clip3.mp4`, and so on.
- Numbering follows score order: `clip1` is the highest-scoring clip.
- Before rendering, if `output/clips/` already has files in it, I ask before overwriting them.

---

## 6. Report

`output/clips_report.md` is written last, after every clip has passed the checks in step 4c.

```markdown
# Clips Report

Source: input/<video>.mp4 (duration 00:41:12)
Transcription: faster-whisper medium, language en
Clips: 6 (threshold 7.0)

| Clip | Start | End | Length | Score | Hook | Payoff | Stands alone | Ending | Hook title |
|---|---|---|---|---|---|---|---|---|---|
| clip1.mp4 | 00:12:04.31 | 00:12:52.10 | 47.8 s | 8.8 | 9 | 9 | 8 | 9 | "Nobody Will Recognize You in 90 Days" |
| clip2.mp4 | ... |

## clip1.mp4: "Nobody Will Recognize You in 90 Days"
- **Time:** 00:12:04.31 → 00:12:52.10 (47.8 s)
- **Score:** 8.8 (hook 9, payoff 9, stands alone 8, ending 9)
- **Reason:** Opens with a bold promise, gives three concrete steps, and ends on a clear call to action.
- **Opening line:** "If you disappear for three months and do these three things..."
- **Reframe:** dynamic face tracking (or: static / centered fallback)
```

Each clip in the report has:

- **Start and end time** in source-video time (`HH:MM:SS.ss`),
- the **score**: the overall score plus the four criterion scores,
- a **short reason**: one or two sentences on why the moment works,
- a **hook title**: a short, punchy title for the post, under about 60 characters, not clickbait that the clip doesn't deliver on.

---

## Run order (when we actually process)

1. Check the tools, then ask you before installing anything missing.
2. Confirm the source file in `input/`.
3. Transcribe, producing `output/transcript.json`.
4. Generate and score candidates, then show you the shortlist.
5. Render and verify the clips into `output/clips/`.
6. Write `output/clips_report.md`.

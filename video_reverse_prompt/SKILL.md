---
name: video_reverse_prompt
description: Reverse-engineer a reference video into prompts — shot breakdown, keyframes, camera/audio analysis, copy-ready T2V/I2V prompts, and high-fidelity recreation plans. Use when the user asks to extract/reverse a prompt from a video （视频反推提示词 / 从视频提取提示词 / 复刻这个视频）, analyze how a video was made, or make a code-generated animation video.
---

# Video Reverse Prompt — 视频反推提示词与复刻工作台

Adapted for Muse from [zhenbai123/GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills)
(MIT, audited 2026-12-30: no credential/env/cookie reading, no upload or telemetry;
the only network path is `skill_finder.py --live` querying GitHub's public search API
with the search terms only). Emphasis here is video-to-prompt reverse engineering;
code-generated video and ecosystem search are secondary paths.

Skill home: `~/workspace/custom-skills/video_reverse_prompt/`
Scripts: `scripts/video_analyzer.py`, `scripts/skill_finder.py` (zero-dependency
Python stdlib, optional numpy; need `ffmpeg`/`ffprobe` on PATH).
Config/preferences persist in this skill's own `.config/` directory, nowhere else.

## When to use

- The user gives a video (upload, workspace file, or a link they want fetched) and
  asks what prompt could have made it, wants the prompt extracted/reversed, wants a
  shot-by-shot breakdown, or wants to recreate/remake it (possibly with a swapped
  subject, e.g. their own character model).
- The user asks how a video was made (AI-generated vs real footage vs code animation).
- Secondary: making a pure-code animation video, or searching open-source video tools.

Do not trigger for ordinary video questions that need no frame-level analysis.

## Path B (primary): reverse a reference video into prompts

1. **Get the file locally.** Use the uploaded/workspace copy as-is. If the user only
   gave a link, fetch it through the normal browser/download route first; never ask
   the user to paste credentials into a prompt or command.
2. **Load the guides you need** (don't read all seven):
   - Always for reverse work: `guides/01-video-forensics-pipeline.md`,
     `guides/03-dossier-and-prompt-reverse-guide.md`
   - Judging AI vs real vs code origin: `guides/02-visual-source-and-audio-guide.md`
   - High-fidelity recreation / subject swap: `guides/04-production-fidelity-standards.md`,
     `guides/05-bilingual-prompt-blueprints.md`
3. **Run the signal-layer analysis** into a workspace output dir:
   ```bash
   python3 ~/workspace/custom-skills/video_reverse_prompt/scripts/video_analyzer.py \
     analyze <video> -o ~/workspace/video_reverse/<slug> --lang zh-CN
   ```
   This produces `DOSSIER.md`, `contact_sheet.jpg`, per-clip tri-frames and
   first/last frames, `waveform.png`, `audit_queue.json`/`audit_notes.json`, and a
   `viewer.html` report. For a fast/highlight moment, add
   `inspect-window <video> -o <out> --start S --end E --step 0.1 --speed 0.25`.
4. **Actually look at the frames.** Read `contact_sheet.jpg` and the clip tri-frames
   with the file-reading tool before concluding anything. Separate observed facts
   (subject, wardrobe, setting, camera move, lighting, on-screen text, audio/BPM)
   from inference (likely model, likely original prompt wording). Never present a
   guessed prompt as the recovered original — it is a reconstruction.
5. **Write the audit back and refresh:** fill `audit_notes.json` with the visual
   findings, then run `video_analyzer.py merge-audit <out> --reviewer agent`.
6. **Deliver, in the user's language (default Chinese):**
   - A compact shot table: time range, shot size/camera move, subject action,
     setting/lighting, audio cue.
   - Copy-ready prompts per shot (or one prompt for a single-shot clip): subject,
     action, scene, camera, lighting, style, negative constraints. Give the Chinese
     version first; add English when the target model works better in English.
   - A first-frame (I2V) image prompt when the user will generate image-to-video.
   - If recreating with the user's own character, swap the subject description for
     their established character reference and keep action/camera/lighting; note any
     shot that won't transfer cleanly.
   - Attach or link `DOSSIER.md` / `viewer.html` when the user wants the full report.
7. **Before any paid generation**, show the exact prompt(s) and expected cost and
   get the user's go-ahead. Checking/preparing is free; spending is not.

## Path A (secondary): open-source video ecosystem search

Read `guides/07-open-source-video-ecosystem.md`. Offline index first:
```bash
python3 ~/workspace/custom-skills/video_reverse_prompt/scripts/skill_finder.py --stats --lang zh-CN
python3 ~/workspace/custom-skills/video_reverse_prompt/scripts/skill_finder.py -t engines --lang zh-CN
```
Live GitHub search is allowed (user-approved) when fresh results matter:
```bash
python3 ~/workspace/custom-skills/video_reverse_prompt/scripts/skill_finder.py --live -q "<terms>" --min-stars 50 --lang zh-CN
```
Only the search terms leave the machine; never put private details, names, or
credentials in a query. Before installing anything found this way, audit it the
same way this skill was audited and report findings first.

## Path C (secondary): pure-code animation video

Follow `guides/06-code-video-director-sop.md`: lock spec, plan by frame ranges,
deterministic `renderFrame(frameIndex)`, render 8–12 keyframes and inspect them
before the full render, programmatic stereo audio, ffmpeg encode + ffprobe verify.

## Guardrails

- Reconstruction honesty: label inferred model/prompt/seed claims as inference.
  A reverse-engineered prompt approximates the look; it does not recover the
  original text, seed, or settings.
- People: default to fictional/generated faces for recreations; don't build a
  prompt to impersonate a real identifiable person from a reference clip.
- Copyright: recreating a style/technique or swapping in the user's own subject
  is the intended use; don't reproduce a copyrighted video shot-for-shot for
  redistribution, and flag it if the request crosses that line.
- Scripts here are audited and local; if a future upstream update is pulled in,
  re-audit before running it.

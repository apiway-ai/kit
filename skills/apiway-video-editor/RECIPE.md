# Edit a YouTube video — steps

Playbook — Edit a YouTube video on the person's computer.
No shell here (a chat, a phone)? Edit it on Apiway's server: the kit-reel recipe, way A, with "wide" at the end of the keep line (keep 1-4,7 wide) — a horizontal 1920×1080 video, the whole frame kept, captions at the bottom. Up to 500 MB and 10 minutes; longer recordings go on the person's computer.
This runs on the person's OWN computer: it needs a shell. Missing tools are yours to install, never a question to the person: ffmpeg (brew install ffmpeg / winget install ffmpeg / apt install ffmpeg) and speech-to-text with word timestamps (whisper.cpp: brew install whisper-cpp, plus its base model).
STEP 1 — Download the editing kit into a new working folder: https://apiway.ai/skills/demo-video-edit/SKILL.md and the files it lists.
Cleaning the speech: download https://apiway.ai/skills/video-edit/CUT.md and tools/pieces.py, tools/nsp.py, tools/sounds.py and follow §3; what is on the screen and when: SCENES.md; look: STYLE.md; infographics (charts, numbers and schemes that move with the voice): INFOGRAPHICS.md with tools/anim.js and fonts/.
STEP 2 — Follow SKILL.md from the kit end to end. Ask only for the folder with the recordings if it was not given.
On request: remove background noise (afftdn) and even the loudness (loudnorm); add the person's intro and outro; write the title and the description; an .srt subtitles file from the transcript; animated infographics for numbers, lists and schemes (INFOGRAPHICS.md).
STEP 3 — Deliver the mp4 and name its path.
STEP 4 — Offer ONE next step: a thumbnail (generate_image), or short reels cut from the long video (the kit-reel recipe).

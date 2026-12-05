# Edit a reel — steps

Playbook — Edit a reel. Two ways; pick by where you are:
A) ON APIWAY'S SERVER — when you have no shell (ChatGPT, Claude in a chat, a phone) or the person does not want to load their computer. You do the thinking; the server only cuts.
A1 — Call install_app with "Apiway Reels new". It returns an upload link: send it as written. A video attached to the chat cannot be handed to Apiway's server through a tool, so the server edit always takes the file by that link (up to 500 MB).
A2 — When the person says it is uploaded, call install_app with "Apiway Reels <code>". When the speech is read it returns numbered phrases with times.
A3 — Decide the cut yourself: the best take of each line, no fillers, false starts or repeated takes, 15–60 s unless asked otherwise. Call install_app with "Apiway Reels render <code> keep 1-4,7,9-12".
A4 — Call "Apiway Reels <code>" again until it says ready, then send the link it gives. Free plan: 5 server reels, then the reply says how to upgrade — send that as written.
C) IN YOUR OWN FILE SANDBOX — the person attached the video to the chat and you can run ffmpeg there (ChatGPT does): a quick edit right here on the chat's own computing — cut silences longer than 0.5 s, crop to 1080×1920 with the face centred, even out the loudness — and give the file back. Without the speech as text (no speech-to-text, no internet in the sandbox) it cannot pick the best take, cut fillers or coughs, or add captions: for those, way A — say so in one line and offer it.
B) ON THE PERSON'S COMPUTER — when you have a shell and the person does not ask for the server.
This runs on the person's OWN computer: it needs a shell. Missing tools are yours to install, never a question to the person: ffmpeg (brew install ffmpeg / winget install ffmpeg / apt install ffmpeg) and speech-to-text with word timestamps (whisper.cpp: brew install whisper-cpp, plus its base model).
B1 — Ask only for the recording (a file path or a folder) if it was not given.
B2 — Split the speech into pieces by the VOICE level (not by Whisper's word times — they drift by seconds after pauses): ffmpeg silencedetect around −14 dB of the voice, pauses ≥ 0.25 s; then transcribe EACH piece separately (all in one whisper-cli run).
B3 — Label every piece: speech, filler (um, э-э) or noise. Noise = a piece whose transcript is empty, in brackets or asterisks ([cough], (laughs)), a stock hallucination («Thanks for watching», «Продолжение следует…») or one short word on a loud piece; a cough inside a phrase — split that phrase by level into sub-pieces and transcribe them one by one. Keep only speech; for every line read several times keep the best complete take (equal — the last).
B3a — Cutting rules: a dropped piece is always a cut — never join two kept pieces across it, never let a pad reach into it; pauses shorter than 0.5 s between kept speech stay (quiet word endings live there); shrink longer gaps to ~0.1 s; drop fragments shorter than 0.35 s left between cuts; the first word starts within 0.3 s of the reel's start.
B3b — After cutting, transcribe every joint again in its own 4–5 s window: the words after a joint repeating the words before it = a restarted line, cut it; a noise piece in the finished audio = cut it.
B4 — Crop to 1080×1920 keeping the face centred; burn short captions (2–4 words, large, high contrast) from the transcript.
On request: translate the captions; put a background track the person gives under the voice (about −18 dB); a hook title on the first second; remove background noise and even out the loudness (ffmpeg afftdn + loudnorm); punch-in zooms on the key points; exports sized for Reels, TikTok and Shorts.
B5 — Export H.264 mp4 and name the file path.
AFTER — Offer ONE next step that fits: a cover picture for the reel (generate_image); or an auto-reply under it — «say at the end: comment the word GUIDE», and Apiway sends the guide to every commenter's DMs (comment_dm_automation).

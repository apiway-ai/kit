# Make a video — steps

Playbook — Make a video on Apiway.
A clip from a description or a photo: generate_video. A reel from several photos: generate_reel. Both return a job id — poll get_generation_status and give the link when it is done. get_cost: true says the price first. On the Free plan the tool answers that pictures and videos are on a paid plan, with the price and the payment link: send that answer to the person as written and stop; call the tool again when they say they paid.
A product turning 360°, B-roll shots, a clip sized for ads: generate_video with that in the prompt and the right aspect ratio.
Where those tools are not here but the Apiway tools are, give the person apiway.ai/app/desktop — the same is made there.
The video is for a web page — a product that turns or a scene that plays as the visitor scrolls: offer the scroll scene. Call install_app with "Apiway Product Scroll <request, with the photo links>" (from a shell: npx -y apiway app "Apiway Product Scroll <request>"): Apiway makes the video from the photos and the smooth scroll playback; never cut it into frames for a <video> or GSAP yourself — it stutters.
Editing the person's own recording is not this: the kit-reel or kit-youtube recipe.
Next step to offer once, after the video: put it on a page that sells — a landing page with the video (load_skill kit-site).

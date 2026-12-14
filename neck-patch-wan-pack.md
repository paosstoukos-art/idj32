# Neck Patch — Wan 3.0 Recreate Pack (480p diagnostic)

Reference: https://vm.tiktok.com/ZN8XMrhGf/
Status: NOT rendered. Higgsfield = 0 credits. TikTok blocked from this session, so the reference wasn't analyzed.
Fill the [BRACKETS] once you've looked at the reference (takes 2 minutes).

---

## 0. Pick the path (10 sec)
- Talking head, static or light camera → **Path A** (steps 1–4)
- Whip pans, fast handheld, hard transitions in the hook → **Path B** (step 5 for the hook, Path A for the body)

---

## 1. GPT Image: swap the avatar and the setting
Screenshot frame 1 of the reference, upload it to ChatGPT with this prompt:

> Keep this photo exactly as it is, down to the last detail: composition, camera angle, framing, lens distance, lighting direction, all identical. Change the setting to [NEW SETTING, e.g. a bright bedroom with a white headboard, morning window light] and keep the same vibe, but make it a different scene. Most importantly, replace the person with [NEW AVATAR, e.g. a 42-year-old woman with shoulder-length dark blonde hair, light makeup, grey ribbed tank top]. She must look completely different. Recreate her pose, facial expression and position exactly. Her neck and jawline must be clearly visible and well lit, with slight natural neck lines and mild skin laxity under the chin. Raw iPhone front-camera look, no beauty filter, natural skin texture.

Second avatar, same chat: "Generate this but for [new avatar]."

**Gate:** framing has to match the original. If the neck isn't visible and lit, regenerate. A neck-patch ad dies when you can't see the neck.

---

## 2. Gemini: reverse-engineer the reference
Upload the reference video:

> If you had to perform the perfect reverse engineering, where your life depended on decoding the first 30 seconds of this video into a single text prompt capable of generating a nearly identical video, what would that prompt be? Describe every movement, expression, cut, line of dialogue, camera angle and distance, frame by frame.
>
> Then adapt it: the product is now a hydrogel neck patch, a clear/peach curved strip applied along the front of the neck under the jaw for neck lines and sagging. The speaker is [NEW AVATAR]. Rewrite the dialogue so it sounds natural from her and keeps the same hook structure, pacing and emotional beat. Claims stay cosmetic only: "look smoother", "tighter-looking", "my neck lines look softer". No medical claims, nothing like "cures", "removes permanently" or "lifts the skin".

### Script fallback (if the reference is a "problem → patch → reveal" format)
- **0–2s HOOK:** (touches her neck, pulls the skin down slightly) "Nobody told me your neck ages before your face."
- **2–6s:** "I was doing everything for my face and ignoring this." (tilts her chin up, shows her neck lines)
- **6–12s:** (peels a patch, smooths it along her neck) "So I started putting these on before bed. Takes ten seconds."
- **12–18s:** (next morning, peels it off slowly, close-up) "Okay... look at that."
- **18–24s:** (runs her fingers along her neck, smiling) "It's so much smoother. I'm actually obsessed."
- **24–28s CTA:** (holds the box to the camera) "They're on TikTok Shop. Grab them while they're on sale."

---

## 3. Audit before you spend a single credit (mandatory)
Check Gemini's prompt against the original:
- [ ] Zoom-in and close-up timing
- [ ] Cut points and shot order
- [ ] Exact dialogue lines and their order
- [ ] Gestures: neck touch, chin tilt, peel moment
- [ ] Camera distance per shot (does the close-up on the peel exist?)

Send every mismatch back to Gemini: "Fix these mismatches and return the full corrected prompt: [list]."

---

## 4. Higgsfield, Wan 3.0
- Resolution: **480p** (diagnostic). Go to 720p once first tries are hitting.
- Aspect: **9:16**
- GPT avatar image → **reference**, never the start frame
- Product photo → reference (the patch shows up in the first 30s)
- Paste the audited prompt

**Fix loop:** if the GPT image is right, every error is a prompt error. List the deviations, have Gemini correct them, regenerate. No re-rolling the same prompt.

---

## 5. Path B hook prompt (only for a chaotic camera hook)
Cut the hook in CapCut. Upload it as @Video 1 and the GPT avatar as @Image 1:

> Use @Video 1 as the primary reference for all movements, facial expressions, gestures, head and body movements, timing, camera angle, distance and framing. The woman from @Image 1 should closely reproduce the performance in @Video 1, following its movements and timing naturally. Use @Image 1 as the reference for the woman's identity, facial features, hairstyle, clothing, lighting, room and entire background. Everything visual stays consistent with @Image 1. Absolute priority: faithful motion and camera reproduction, consistent identity and environment from @Image 1.

Then stitch it with the body and run the full audio through the ElevenLabs Voice Changer so it's one voice.

---

## 6. Edit and sound map (CapCut)
| Time | Visual | SFX / edit |
|---|---|---|
| 0.0s | Hook frame | Hard cut-in, no fade. Low **bass hit** on the first word |
| 0–2s | Neck pull | Punch-in zoom 110% to 125% over 0.3s, **whoosh** |
| 2–6s | Chin tilt | Subtle **record scratch** or "huh" on "ignoring this" |
| 6–12s | Patch peel + apply | **Sticker peel** SFX (ASMR crinkle), 1.2x speed on the apply |
| ~12s | Night → morning | **Clock tick → bright chime**, white flash transition, 4 frames |
| 12–18s | Morning peel, close-up | Cut the music. Raw **slow peel** ASMR only. Builds tension |
| 18–24s | Reveal | Music back in, **sparkle/shimmer** on "smoother" |
| 24–28s | CTA box | **Cash register / pop** when the box hits the frame, captions bounce |

- Captions: white bold, black stroke, 2–4 words per line, keyword highlighted in yellow
- Music: trending low-volume lo-fi or a TikTok trending sound at about 15% under the voice
- Keep the cut under 30s for a test

---

## Before you hit generate
- **Fund Higgsfield.** The balance is 0. One 480p Wan test is cheap. Budget about 5 tests per concept.
- **ElevenLabs** has 126 characters left this cycle. That's not enough for a voice change on a 28s video. Top it up if you go Path B.

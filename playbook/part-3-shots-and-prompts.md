# Playbook part 3 of 4 — Realistic Mini Dramas v1.4.0-rc1

## 5. GENERATE EVERY SHOT (S01 → S[N], in order)

**Ledger:** update the progress ledger (Section 2d) after each accepted generation (`S07 → generation ID, submitted`), and post a checkpoint in chat at least every five shots and after the last shot.

The dialog **remembers the previous shot's values and can reset checkboxes**, so set every field every time. Use Library can select an existing starting image. The **New Multi-Shot** badge indicates support for cuts within a prompt; use a single clear beat by default.

**Mock Documentary only.** Work serially. Use the last selected frame as a description for the next still. Keep the same portrait in each slot when both people stay visible, even when the speaker changes. Compare faces, hands, screen sides and prop state before animating. Keep the original portraits as anchors throughout. Do not assume video continuation or voice uploads.

For each shot:

1. If the dialog is closed: **Create with AI** → **Create Video From Prompt**.
2. Select the planned ratio (**Vertical 9:16** by default, **Landscape 16:9** for a requested wide Mock Documentary) and read it back. If an original-aspect-ratio **Warning** appears, click **Close** and generate a fresh matching image. Never reuse the mismatched image.
3. **Image Type** → per Section 3.
4. **Use Creative mode** → ON or OFF per Section 3.
5. **Automatically enhance my image prompt** → **OFF**. The v4 app may still rewrite the image prompt, so check the resulting image and use references for consistency.
6. **Use Consistent Character** → ON if you made character images in Section 4 and one of those characters is in this shot; otherwise OFF. Set the slots for this shot (they can keep the previous shot's images, so empty or swap them with the trash icon on a thumbnail): **Reference Photo** = the main character in the shot (keep the same lead slot in documentary two-shots), **Reference Photo 2** = a second character, or empty. Fill a slot with **Reference Photo** → **Select Image** → **My AI Images** → the character image → **Choose**. Picker facts: single-click a folder to open it (a double-click can close the picker); the first click on **Reference Photo** may only scroll it into view, so click again; if the picker shows "Empty." click **Back**; images sort Newest first and are captioned with the first words of their prompt, not a name you chose. One reference per character in the shot; **More** reveals optional Reference Photo 3 and 4. A saved character or place can also be selected using **Use Character** or **Use Place**; check which slot was filled. **Use from Library** is not for characters.
7. **Lipsync HD Video** → OFF. **Narration Video** → OFF. The video prompt creates the dialogue and sound natively.
8. **Image Prompt** → select all, delete, then type the shot's image prompt (template in Section 6). Before every new Create Image, re-read the Image Prompt box and check it holds this shot's full prompt (beginning and ending).
9. **Video and Audio Prompt** → select all, delete, then type the shot's video prompt (template in Section 6). Begin with the shot tag, e.g. `S07 —`, followed by “Use the supplied image as the opening frame.” A rewritten title may not retain the tag; record the job ID and creation time. The same tags recur in every drama the user makes, so later you match clips by shot number, the generation ID in the ledger and this production's creation time (Section 7a), never by tag alone.
10. **Advanced Mode** → ON. Then:
    - **Automatically enhance my video prompt** → check it is unticked (it usually shows unticked once Advanced Mode is on; click it only if it is ticked)
    - **Video Only (No Sound)** → OFF
    - **Manual Video Length, sec** → ON, then set the slider to the planned raw seconds for Mock Documentary, otherwise **4** (no dialogue) or **5** (dialogue). The slider runs 3 to 10 in steps of 1 and shows **5** when the box is first ticked; it keeps its last value between shots while the dialog stays open, so a silent shot after a dialogue shot still reads 5. Set it and re-read the value before every **Create Video**. To set it: click the slider, then press Arrow Left/Right until it reads the target, or drag it.
11. **Share this in the public gallery** → **uncheck it**. It is ON by default and turns back on when the dialog reopens.
12. Click **Create Image**. It takes about 30 to 55 s. One new image comes back at the TOP of the dialog. Scroll up, inspect it and select the correct new image before **Create Video**. Earlier results can remain in the strip.
13. Glance at it for 2 seconds. Regenerate it ONCE only if it's clearly broken: wrong ratio or reversed interview positions, a close-up that came out full-body (check the prompt used the upper-body character line and the mid-chest framing sentence from Section 6 first), wrong number of people, wrong style, mangled face or hands, wrong character, or a missing required setting or background landmark when that shot should show it. Otherwise keep it.
14. Scroll the dialog down if needed and click **Create Video** ONCE.
15. Read the result:
    - Toast *"Your video will appear in your Media Library…"* and/or *"Video: <id>"* → success. Write `S## → id, submitted` into the ledger now.
    - *"You can generate up to 5 AI videos in parallel…"* → nothing was created. Wait for a running job to finish (60 s, then 2 min, then 4 min), then click **Create Video** once more. After four tries with no progress, mark the shot `blocked` in the ledger and follow Section 9.
    - No toast, a timeout, or you are not sure the click registered → do NOT click again yet. Open **My AI Videos** (Media Library), look for a new card with this shot number created just now, and check the ledger. Resubmit only if nothing was created.
    - Login, verification, Terms, payment or upgrade screen → see Section 9.
16. **Standard only.** Do NOT wait for the video to render (in the live test, four 4 to 5 s videos rendered in parallel in about 8 to 9 minutes). When a video finishes, a toast "The generation of your AI Video has been successfully completed." with **Show me** appears; it can stay about 10 seconds and cover the top of the editor's ≡ menu, so wait for it to go or close it before clicking menu items. Go straight to the next shot: overwrite the prompts and re-check the settings (steps 2–11). After the last shot, post a checkpoint and go to Section 7. Close the dialog only if you must, using the top-right **X**, because the "Close" button is unreliable.

**Step 16 for Mock Documentary.** Wait for this ID in My AI Videos using the refresh and failure procedure in 7a steps 4–5. Review the clip now, including Section 7a caption QC. Pick a usable range before designing the next image. Mark the last believable change as the out, even if motion continues into a bad tail. In a clip with speech the out is always the clip's last frame: never trim its end. Record it per 2d. If a face drifts, a line goes to the wrong mouth or the listener anticipates the reveal, shorten the range or simplify the task and retry within the same two-attempt limit as 7a. If dropped, continue from the preceding kept state. If playback is unavailable use the planned state and flag it. After the last shot checkpoint and continue to Section 7.

## 6. PROMPT TEMPLATES

**V4 prompting update.** Generate and inspect the starting image before animating. Write visual direction that matches the selected image, in a flowing present-tense paragraph. Describe one main action and one camera move per beat, with clear cause and effect and the resulting pose. For a change of shot, use “Hard cut to a [shot type]” in prose; no timestamps or labelled shot blocks. Keep the existing shot tag for production tracking, but match generated clips by job/asset ID and creation time as well: v4 rewriting may change displayed names. Repeat necessary identity, outfit, style, location and voice descriptions in each independent clip. Images and image-to-video prompts may be rewritten even when enhancement is off; inspect results instead of assuming exact words reach the model.

For speaking close-ups prefer a stable camera and a sharp, in-focus face. Name the speaker, delivery, language and exact quoted words, paste that character's exact VOICE ANCHOR after their name, and keep lines short. For silent action explicitly request no dialogue or voices while retaining the workflow's sound effects. These are guidance from small dev tests, not a quality guarantee.


### Mock Documentary only

Use Section 2's upper-body framing rule. Keep the opening image an instant before the change. Copy the same location, light, identity and voice words on every return.

```
[Style tag] [Framing and matching camera position]. [Visible Bible lines and framing sentence.] [Who is left/right, whose eyes meet, hand and object position at previous out.] [Location, light direction, background anchor.] No lettering.
```

```
S[##] — [cue]. Use the supplied image as the opening frame. [Style tag] Continue [physical action]. As [contact], only [name] ([VOICE ANCHOR, exact]) says “[line]” to [partner], [delivery]. On “[word]” [small change]. [Silent partner] tries to [specific task], [visible evidence]. [Operator response]. Finish on [new state]. [Name] finishes the last word at least 1 second before the clip ends. Match the still and keep other lips still. Close clear speech over [continuous ambience and one practical sound]. No music. No subtitles. No on-screen text.
```

Omit the speech cues on silent clips and specify no speech. Example direction for a missed memory — on touching the coat pocket she starts to name the station. She finds the ticket, sees a different colour and lets the sentence go. The operator holds both faces. If an actor laughs on cue, give them a fact to verify and hold until their eyes settle.

### Standard formats only for the rest of Section 6

#### Image prompt = the first frame of the shot
```
[Style tag] [Framing: extreme close-up / close-up / medium / wide / over-the-shoulder], vertical 9:16 composition. [Character Bible line for each visible character, verbatim: the upper-body line for extreme close-up, close-up and over-the-shoulder; the full line for medium, medium-wide and wide][ Close shots only: Framed from mid-chest up, legs and feet out of frame.], [exact pose at the instant the action begins, already mid-motion], [PROP ANCHOR line, exact, for each key prop in frame, with its current state], [screen position: left/right/center], [eyeline]. [Fixed location line: place, recognizable background landmarks and their positions, time of day and light direction]. [Describe the background actually visible from this shot’s camera angle and leave room for the required surroundings.] [Key props and how many]. Dynamic composition with framing appropriate to the story and shot.
```
Show the character already in motion or mid-emotion. No neutral standing poses. Use the recurring location line from Section 2. The neutral background belongs only to reference portraits; scene images must show the intended setting where the framing allows. Inspect the selected image for the required surroundings before animation, and do not expect the video prompt to add a missing set.

**Framing and wardrobe:** in an extreme close-up, close-up or over-the-shoulder shot, use an upper-body version of the Character Bible line (name, age, face, hair, skin, top, accessories and signature detail only; no trousers, skirt, shoes or boots) and add `Framed from mid-chest up, legs and feet out of frame.` right after the character lines. The full line, outfit included, goes only in medium, medium-wide and wide shots. In the live test (2026-12-18) a close-up prompt that named trousers and boots came out full-body.

#### Video prompt = what happens in the clip
```
S[##] — [3–6 word shot cue]. Use the supplied image as the opening frame. [Style tag] Motion starts on the very first frame: no static opening, no slow start, no fade-in. [Camera: fast push-in / handheld follow / whip pan / snap zoom / locked]. [Character name and visible traits] [one clear, decisive action, consistent with the opening image]. [If dialogue:] [Name] ([VOICE ANCHOR, exact]) says in [language], [delivery for this line]: "[line, max 8 words]". Only [Name] speaks; everyone else keeps their mouth closed. [Name] says the whole line and finishes the last word at least 1 second before the clip ends, then keeps their mouth closed to the last frame. The action resolves clearly; keep the camera and subject aligned with the opening frame. [PROP ANCHOR line, exact, for each key prop in frame.] Keep faces, hair, outfits and props identical to the start image. Sound: [1–2 punchy sound effects], [ambience]. No music. No subtitles. No on-screen text.
```

#### Standard pacing rules
- Use present-tense, high-energy verbs: *slams, grabs, whirls, snaps, lunges, freezes, shoves, rips*.
- Never write *slowly, gradually, pauses, lingers, takes a moment, contemplates, a long beat*.
- Start the line promptly when appropriate, while leaving enough time for natural intelligible speech.
- The clip ends on the action, not after it. A dialogue clip never ends on a word: the last word finishes at least 1 second before the clip ends.
- Write the closing `No music. No subtitles. No on-screen text.` once. The only extra wording allowed is for a clip that came back with burned-in letters (Section 7a QC): its one regeneration adds `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.` right after the spoken line.

#### Example (3D style, shot 1 of a 45 s drama)
- **Image:** `Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Close-up, vertical 9:16 composition. MAYA — 28, sharp cheekbones, brown eyes, black shoulder-length bob, warm olive skin, red leather jacket over white tee, silver hoop earrings. Framed from mid-chest up, legs and feet out of frame. Mid-turn toward camera with eyes wide in shock, holding a cracked phone up to the lens, center frame. Neon-lit apartment hallway at night, magenta and cyan light. One phone. Dynamic composition, subject fills the frame.`
- **Video:** `S01 — Maya sees the text. Stylized 3D animated feature-film look, …, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. Maya whips the phone toward camera, screen glowing. Immediately, within the first half-second, Maya says, sharp and fast: "He's not dead. He's downstairs." Only Maya speaks. The action and the line finish by second 3: Maya says the whole line and finishes the last word at least 1 second before the clip ends, then keeps her mouth closed to the last frame. Keep face, hair, outfit and phone identical to the start image. Sound: phone buzz, sharp breath, distant door slam. No music. No subtitles. No on-screen text.`


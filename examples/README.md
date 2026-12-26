> Example from the previous workflow version. Use current PLAYBOOK.md for v4 prompting and UI steps.

# Example packs

Copy-ready reference productions built exactly to `PLAYBOOK.md`: each uses its own format’s shot math, style row, prompts and pacing. Each prompt is written out in full, with the style tag and the Character Bible text spelled out every time, so nothing has to be filled in.

| Pack | Style | Image Type / Creative mode | Length | Shots |
|---|---|---|---|---|
| [realistic-the-last-delivery.md](realistic-the-last-delivery.md) | Realistic | Photorealistic (Cinematic) / OFF | 45 s | 15 |
| [mock-documentary-the-sound-archive.md](mock-documentary-the-sound-archive.md) | Mock Documentary | Photorealistic (Cinematic) / OFF | 45 s | 7 |
| [3d-hold-the-line.md](3d-hold-the-line.md) | 3D | 3D / ON | 30 s | 10 |
| [2d-office-heist.md](2d-office-heist.md) | 2D | 2D / ON | 30 s | 10 |

## How to use them

For **The Sound Archive**, review each render and carry its last usable frame into the following setup. Keep the thinking pauses. Use the clip table in that pack for durations.

- **The AI producer** can imitate these to see the expected quality and density: in standard formats use a hook in S01, one action and at most one ≤8-word line per shot, motion from the first frame, a twist at about 70%, and a payoff ending. The workflow does not require reading these files.
- **A person** can paste a pack into VideoExpress shot by shot, field for field:
  1. Make the chest-up character reference images (they use each character's upper-body line) and save each one with **Save Image** (floppy icon on hover; it lands in My AI Images; **+ Consistent Character** only if Save Image is missing). In each shot, tick **Use Consistent Character** and put the character into **Reference Photo** (a second one into **Reference Photo 2**) via Select Image → My AI Images → Choose; leave **Use from Library** alone.
  2. For each shot, set the settings from the pack's table, paste the **Image Prompt**, click **Create Image** (it returns two images: click one to select it), paste the **Video and Audio Prompt**, set **Manual Video Length** (7 or 8 s in The Sound Archive, otherwise 4 or 5 s), uncheck the public gallery, then click **Create Video**.
  3. Play or scrub every spoken clip for captions drawn into the picture (each pack's Edit notes say what to do). Then **≡** → **New**, click **Vertical 9:16** on the canvas, drag S01→S[N] onto track 1, click **Auto Align Clips**, trim each clip to its listed target (never the end of a dialogue clip), align again, then **Save** (the first Save asks for the project name) and **Export Video** → **Create**. The file is hosted in **My Videos** for up to 50 days.
- **New stories:** keep the structure, then swap the Character Bible, locations and beats.

Trim targets add up to about 57.7 s, 38.8 s and 38.0 s for the 45 s and 30 s dramas (and 45 s for The Sound Archive). They run over the target length because dialogue clips keep their whole end; that is accepted, and no dialogue clip is shortened at the end to hit a target. Generated clips vary, so trim by what's actually on screen and use the targets as a guide.

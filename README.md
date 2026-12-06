# AI Video Prompt Playbook for Creators

A practical, field-tested prompt system for making AI-generated story videos —
3D kids' stories, history explainers, and short films — with tools like
Google Flow (Veo), Gemini, Runway, Kling and similar image-to-video models.

Built and used in production by **Reman** (Wow Tales / EverAfter Magic),
an independent creator making AI films from a phone in Odisha, India.
Every rule here exists because a real video failed without it.

## The method (in order)

1. **Director's script first.** A scene must say what happens, the emotion,
   the camera, the light, and the sound. A vague scene makes vague prompts.
2. **Character reference sheets before scenes.** For every character, write
   one full design description. That approved text becomes the
   **Character Lock Block** — paste it *verbatim* into every later prompt
   for that character. Never re-describe a character from memory.
3. **Keyframe still before video.** Generate the strongest single frame of
   the scene as a still. Approve it before spending video credits.
4. **Frames-to-video.** Animate *from* the approved still. One clip = one action.
5. **Anchor reference fix.** If the model confuses who is who or what
   happens, do not keep re-rolling: generate ONE still of the exact problem
   moment, feed it as an extra reference, then regenerate.
6. **Draft first, quality second.** Test the prompt on the cheap/fast model
   setting; re-run the winning prompt at full quality only.

## Anatomy of a video prompt

Every video prompt contains, **in this order**:

1. **Character Lock Block(s)** — verbatim design text for each character.
2. **Action** — one clear action, who does it, in plain words.
3. **One camera move** — named, with speed (e.g. "slow smooth tracking shot
   moving left to right"). Never more than one move. Camera is always slow,
   smooth and steady.
4. **Cinema block** — style + lens/light/palette/grain line, e.g.
   "3D Pixar-style animation, soft cinematic lighting, warm morning
   sunlight, shallow depth of field, rich colour, subtle film grain".
5. **Negatives** — always:
   `no camera shake, no jitter, no vibration, no morphing, no warping faces, no extra limbs, no text, no watermark, no sudden cuts`

## Hard rules (never break)

- No shake, jitter or vibration, ever. Still frames stay perfectly still.
- When matching a reference video's look, use a frame of it as the style
  reference — and compare side by side before delivering.
- Keep the full frame; never crop or trim the picture in edits.
- Subtitles are a separate `.srt` file, never burned into the film.
- Story films: characters speak in their own voices; music underneath;
  the film ends where the voice ends.
- Originality: from any reference video take only the *topic and facts* —
  script, visuals, title and thumbnail are always your own.

## Templates

Copy-paste starting points:

- [`character-lock-block.md`](character-lock-block.md) — character reference sheet + lock block
- [`keyframe-still.md`](keyframe-still.md) — hero frame still prompt
- [`frames-to-video.md`](frames-to-video.md) — image-to-video prompt
- [`anchor-fix.md`](anchor-fix.md) — the fix for identity/action confusion

## Who made this

Reman — AI video creator (YouTube: Wow Tales, EverAfter Magic).
This playbook is the working system behind those channels, shared so other
small creators can skip the expensive mistakes.

## License

MIT — use it, remix it, ship your films. A credit or a link back is kind
but not required.

# Template: Anchor Reference Fix

When the video model confuses **who is who** or **what is happening**,
re-rolling the same prompt rarely fixes it. Instead:

1. Scrub the failed clip and find the exact moment it goes wrong.
2. Generate ONE still of that exact moment (use the keyframe template),
   with the correct characters, positions and action frozen clearly.
3. Feed that still as an **extra reference image** alongside the start
   frame, and regenerate the clip with the same prompt.

## Anchor still prompt

```
[CHARACTER LOCK BLOCKS — verbatim, for every character]

Anchor frame: [describe the problem moment exactly — who stands where,
who holds what, who looks at whom. Be more specific than feels necessary.]

[CINEMA BLOCK]

Vertical 9:16, no text, no watermark.
```

## Common confusions and their anchor frames

- **Two similar characters swap faces** → anchor frame with both faces
  clearly visible, side by side, looking at camera.
- **An object changes hands wrongly** → anchor frame at the exact handover
  instant, hands and object large in frame.
- **The action reverses direction** → anchor frame mid-action with a
  strong directional cue (dust trail, motion lines in the set, gaze).

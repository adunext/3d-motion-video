# 3D Motion Video · 0.1 Beta

[中文](README.md) · [Skill](skills/3d-motion-video/SKILL.md) · [Technical principles (Chinese)](PRINCIPLES.md) · [Verification (Chinese)](CHECKS.md)

## [Download the 2026 Time Train template](https://github.com/adunext/3d-motion-video/releases/download/time-train-v1.0.0/time-train-2026.motion)

Replace a photo and a video for each month in ADu Director, or use a local AI assistant with the [Python script and instructions](templates/time-train/). [Watch the 13.5-second preview](https://github.com/adunext/3d-motion-video/releases/download/time-train-v1.0.0/time-train-preview.mp4).

## Protocol and Skill

What should a talking-head video show when a camera leaves its screen for three seconds and comes back? How can a change in a data series update both an object's height and its label?

This draft describes a shared timeline for speech, media surfaces, objects, camera motion, captions and audio. It includes the design principles, observable checks and an installable Agent Skill. Time Train ships separately as a source-included .motion example for ADu Director. The draft does not define a portable file format.

## Install the Skill

Ask Codex to install the Skill from [skills/3d-motion-video](https://github.com/adunext/3d-motion-video/tree/main/skills/3d-motion-video), then restart Codex. For a manual installation, [download the 0.1 Beta Skill](https://github.com/adunext/3d-motion-video/releases/download/v0.1.0-beta.1/3d-motion-video-skill.zip) and extract the `3d-motion-video` folder into `$CODEX_HOME/skills/` (default `~/.codex/skills/`).

```text
Use $3d-motion-video to storyboard “In five years we grew from one store to ten.”
Plan a 10-second vertical shot at 60 fps. Show how the numbers drive the scene,
then identify what to check if the count changes to twelve.
```

With text alone, the Skill produces a shot plan with estimated timings. Supply timecodes, recordings or an existing project to refine or check the result. Rendering requires your own assets and rendering environment.

## The model

1. **Mark the narration.** Identify the start, emphasis and release of an action. Revisit these anchors if the narration changes length.
2. **Bind the inputs.** Validate media, text and data together. Derive geometric dimensions and visible labels from the same accepted input.
3. **Place media in the world.** Honor orientation, pixel aspect ratio and the chosen fit or crop policy. Apply the camera projection and depth test. Place viewer captions after the spatial render.
4. **Evaluate at a time.** At frame rate F, zero-based frame n represents n / F seconds. Adjacent clips use half-open intervals. A media surface playing forward at rate r, starting at time a with source offset s, samples s + (t − a) × r.
5. **Mix once.** Assign one owner to each audible track. A surface used for pictures alone should not duplicate the voice in the master mix.
6. **Test seeks and exports.** Resolve the requested media frame before presenting a result. Compare the same frames in shuffled orders. Check both sides of every segment boundary and decode the final file.

For example, a clip starting at timeline second 4 with source offset 1.5 and normal speed must show source second 5.5 at timeline second 8. Visibility does not pause its clock.

## Status

The [Chinese draft](PRINCIPLES.md) describes the model in detail. Feedback on timing, input replacement and reproducibility is welcome through [Issues](https://github.com/adunext/3d-motion-video/issues). Share observations and numbers without private footage or project files.

## Acknowledgments

阿杜 · Motionrises · MotionGit · GPT 6.3 Astra · Claude Fable 5.2 · Aripu 1.1

## License

The protocol documents and Skill are available under the [Apache License 2.0](LICENSE).

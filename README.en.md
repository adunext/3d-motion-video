# 3D Motion Video · 0.1 Beta

[中文](README.md) · [Technical principles (Chinese)](PRINCIPLES.md) · [Verification (Chinese)](CHECKS.md)

What should a talking-head video show when a camera leaves its screen for three seconds and comes back? How can a change in a data series update both an object's height and its label?

This draft describes a shared timeline for speech, media surfaces, objects, camera motion, captions and audio. It publishes the design principles and observable checks. Scene templates, assets, product code and runtime implementations remain outside this release. The draft does not define a portable file format.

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

## Credits

Jointly developed and released by 阿杜, Motionrises, MotionGit, GPT 6.3 Astra, Claude Fable 5.2, and Aripu 1.1.

## License

The documentation in this repository is available under the [Apache License 2.0](LICENSE).

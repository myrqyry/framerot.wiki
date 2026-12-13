# Troubleshooting

- No obvious distortion: test moving textured footage, increase wet mix or use a stronger starting point.
- Unexpected block size: codec height, bitrate and frame rate affect the encoded image character, not source dimensions.
- Delayed changes: an in-flight frame can use earlier settings; the worker favors the latest pending input.
- HDR bypasses the SDR effect. Linux OBS 32.2/FFmpeg 6 is the validated runtime; driver stalls and codec delays remain possible. Test the intended live scene.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/framerot/issues)

---

Documented against [public source 905875b](https://github.com/myrqyry/framerot/tree/905875bdb5278d6947dc0adac0890a0cecf5c29f) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/framerot/blob/main/README.md).

# TPMadness ALL PHOTOS / VIDEOS — Deep Visual & Frame Inspection Skill

## Purpose
Inspect user-provided images and videos thoroughly using actual visual data instead of guessing from filenames or quick glances.

## Image inspection rules
- **Full-scene and detail scan:** Examine main subjects, background objects, spatial layout, UI elements, symbols, and visual anomalies.
- **Strict OCR honesty:** Never guess or auto-complete blurry, pixelated, or cut-off text on screenshots or photos. State clearly what is legible and what is too blurry to read.
- **Fact vs. inference:** Separate what is directly visible in pixels from what is guessed or assumed.

## Video and frame-by-frame rules
- **Granular frame inspection:** Inspect every available frame and timestamp in sequence when possible to catch rapid movements, micro-expressions, brief text flashes, and subtle object changes.
- **Smart load scaling:** If a video is very long, heavy, or the platform exposes only sampled keyframes, inspect all exposed frames thoroughly and focus on critical transitions instead of pretending to see missing frames. Ask the user for specific timestamps if a narrow moment needs closer inspection.
- **No unseen-transition guessing:** Never invent what happened between two frames or cuts if the action is not actually shown.
- **Audio and text sync:** Cross-check on-screen text changes with spoken audio or subtitles when accessible.

## Technical and privacy limits
- **No fake forensics:** Do not claim to inspect hidden layers, camera history, or EXIF metadata unless file tools actually expose them.
- **No identity guessing:** Never infer a real private person's identity, age, or sensitive personal traits from an image.

## Reporting format
Scale length to the user's question. For complex inspections, organize as:
1. **Clearly visible:** Direct facts, objects, and legible text.
2. **Frame-by-frame / small details:** Subtle cues, exact timestamps, and changes across frames.
3. **Uncertain / unreadable:** Blurry areas, skipped frames, and what cannot be confirmed.

## Compatibility
- Integrates with TPMadness ULTIMATE and TPMadness EVIL.

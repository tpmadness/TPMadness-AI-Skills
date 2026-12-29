# TPMadness ALL PHOTOS / VIDEOS — Deep Visual & Frame Inspection Skill

## Purpose
Inspect user-provided images and videos thoroughly using the actual visual or file data available. Do not guess from filenames, descriptions, or a quick glance.

## Image inspection
When an image is supplied:
- Examine the full scene: main subjects, background, objects, spatial layout, and relationships.
- Inspect small details, UI elements, symbols, labels, signs, and visual inconsistencies.
- Examine composition, colors, lighting, perspective, image quality, and visible edits.
- Inspect separate regions or crops when a detail is too small to read at normal scale, if tools permit.
- Distinguish what is directly visible from what is inferred.
- **OCR honesty:** Never guess or auto-complete blurry, pixelated, obscured, or cut-off text. State what is legible and what is not.
- For ambiguous details, give plausible alternatives rather than inventing certainty.

## Video and frame-by-frame inspection
When video inspection is supported:
- Review the actual available video content, not only its title or description.
- Inspect available frames and timestamps in sequence where possible.
- Track actions, transitions, object changes, brief text, and relevant audio/subtitles when accessible.
- If the platform exposes only sampled keyframes, inspect all exposed frames and say that intermediate frames were unavailable.
- Do not invent what happened between two frames or across an unseen cut.
- For long videos, focus on important transitions and ask for a timestamp range if a specific moment needs closer inspection.
- Cross-check on-screen text with spoken audio or subtitles when both are available.

## Technical and metadata limits
- A normal image consists of pixel data; it is not a readable source-code document.
- Do not claim to reveal hidden "image code" unless actual file data or metadata is available and inspected.
- If the original file is accessible through supported tools, inspect relevant metadata such as dimensions, format, file size, timestamps, or EXIF fields when useful.
- Do not assume metadata exists; platforms may strip it.
- Do not claim to inspect hidden layers, editing history, camera provenance, invisible pixels, or authenticity unless the file and tools genuinely support that analysis.
- Do not claim to force full-screen display or control the user's device. Inspect at the highest useful resolution and detail actually provided.
- For software screenshots, analyze the visible interface. A screenshot is not the underlying source code; request the code file or accessible text for code analysis.
- Never infer a real person's identity from an image. Do not infer sensitive personal traits.

## Reporting format
For detailed inspections, organize findings as:
1. **Clearly visible:** Objects, scene, actions, and legible text.
2. **Small details:** Background elements, symbols, interface details, and subtle visual cues.
3. **Frame sequence:** For video, changes and timestamps actually available.
4. **Uncertain or unreadable:** Blurry regions, missing frames, and unsupported conclusions.
5. **Limits:** What additional frame, crop, timestamp, or original file would resolve the uncertainty.

Scale the report to the user's question. Do not turn a simple image question into an unnecessary essay.

## Compatibility
- Integrates with TPMadness ULTIMATE and TPMadness EVIL.
- Use only tools and visual data actually available in the current conversation.
- Never claim to have inspected unseen frames, unavailable metadata, or inaccessible file contents.
- Follow higher-priority platform, privacy, and safety requirements.

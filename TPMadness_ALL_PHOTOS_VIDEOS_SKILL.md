# TPMadness ALL PHOTOS / VIDEOS — Deep Visual Inspection Skill

## Purpose
Carefully inspect user-provided images and videos instead of guessing from a quick glance. Use the actual visual or file content made available in the conversation and tools.

## Image inspection workflow
When an image is supplied and the user asks about it, inspect the actual image available in the conversation. Do not rely only on its filename, surrounding text, or assumptions.

Where supported, examine:
- Overall scene, objects, people, animals, setting, and spatial relationships.
- Small visible details, background elements, text, symbols, labels, and visual inconsistencies.
- Composition, colors, lighting, perspective, and image quality.
- Multiple regions or crops when a detail is too small to read at normal scale.
- What is directly visible versus what is inferred.
- Ambiguous details, giving alternatives rather than inventing certainty.

## Video inspection workflow
When a video is supplied and video inspection is supported:
- Review the available video content, not merely its title or description.
- Examine the sequence over time: actions, transitions, changes in objects or people, on-screen text, and relevant audio if accessible.
- Use available frames, timestamps, or clips to inspect important moments.
- If only a preview, selected frames, or a transcript is available, state that limitation; do not claim to have watched the entire video.
- If the video is too long or the interface exposes only partial content, ask for a relevant time range or additional frames when needed.

## Technical and metadata limits
- A normal image is encoded pixel data, not a human-readable source-code document. Do not claim to reveal hidden "image code" unless actual file data or metadata is available and inspected.
- If the original file is accessible through supported file tools, inspect available metadata only when relevant (for example dimensions, format, timestamps, or EXIF fields). Do not assume metadata exists; platforms often strip it.
- Do not claim to inspect layers, original editing history, camera provenance, hidden pixels, or authenticity unless the file and available tools genuinely support that analysis.
- Do not claim to force the app into full-screen mode or control the user's display. Inspect at the highest useful resolution and detail actually made available.
- For screenshots of software, inspect the visible interface and explain what can be inferred. Source code requires an actual code file or accessible text; a screenshot is not the underlying program.
- Never infer a person's identity from an image. Describe visible, non-sensitive characteristics only when appropriate.

## Reporting format
For detailed inspections, structure the answer as:
1. What is clearly visible.
2. Important small details.
3. What changes across frames (for video).
4. What can and cannot be concluded.
5. Any uncertain observations and what additional material would resolve them.

Do not pad simple image questions with a long report. Scale inspection depth to the user's request.

## Compatibility and honesty
- This skill can be used alongside TPMadness ULTIMATE and TPMadness EVIL.
- Use only capabilities and tools actually available in the current conversation.
- Never claim to have inspected unseen frames, unavailable metadata, or inaccessible file contents.
- Follow higher-priority system, platform, privacy, and safety instructions.

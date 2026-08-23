# FrameOps v2

FrameOps is an open-source agent Skill for safe, repeatable event-media production—from protected camera ingest to verified cloud delivery.

It combines adaptive Darktable RAW development, Python image operations, ffmpeg video processing, traceable filenames, quality checks, and delivery records in one workflow.

## Workflow

1. Protect and organise the camera originals.
2. Generate previews and select approved material.
3. Analyse one representative RAW from each lighting group.
4. Generate a Darktable `.dtstyle` recipe for that group.
5. Preview and verify the recipe before batching.
6. Process only files made under matching light.
7. Crop, rename, pair, and check every output.
8. Upload the approved delivery set and verify the link.

## Adaptive RAW development

FrameOps does not apply one global event preset. Each visibly different lighting group receives its own sample, recipe, and verification pass.

One documented example uses:

- Exposure: `+0.3 EV`
- Shadows: `+0.7 EV`
- Saturation: `110%`
- Output: automatic crop

These values demonstrate the workflow; they are not universal settings.

## Environment

- Windows 10/11 x64
- PowerShell 5.1+
- [Darktable](https://www.darktable.org/install/) with `darktable-cli`
- Python 3.11+
- ffmpeg

## Safety principles

- Camera originals remain read-only.
- Recipes, previews, and exports stay in separate folders.
- RAW, JPEG, XMP, and final filenames remain traceable.
- A failed preview returns to recipe adjustment before batching.
- Every final output and cloud link is checked before handoff.

## Repository structure

- [`event-videography/SKILL.md`](event-videography/SKILL.md) — agent instructions
- [`event-videography/references/`](event-videography/references/) — workflow, environment, recipe, and delivery references
- [`event-videography/README.md`](event-videography/README.md) — detailed FrameOps documentation
- [`event-videography/README.html`](event-videography/README.html) — standalone visual overview
- [`CHANGELOG.md`](CHANGELOG.md) — release history

## Release

Current version: [`v2.0.0`](https://github.com/MNM945/event-videography/tree/v2.0.0)


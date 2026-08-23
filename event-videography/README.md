# FrameOps v2

FrameOps is an open-source agent Skill for safe, repeatable event-media production. It connects protected ingest, review decisions, adaptive Darktable RAW development, Python image operations, ffmpeg video processing, traceable naming, and cloud delivery.

## What is clearer in v2

- One concise Skill file with focused references.
- A single camera-to-cloud workflow instead of overlapping procedures.
- Adaptive `.dtstyle` recipes generated per lighting group.
- Python replaces the previous batch-image dependency.
- Explicit source protection, preview verification, naming, QA, and delivery gates.

## Environment

- Windows 10/11 x64
- PowerShell 5.1+
- [Darktable](https://www.darktable.org/install/) with `darktable-cli`
- Python 3.11+
- ffmpeg

## Camera file to cloud delivery

1. **Set up and protect** — create the dated structure, copy cards, pair metadata and sidecars, and keep camera files read-only.
2. **Review and select** — generate previews and record Keep, Trim, or Reject before processing.
3. **Analyse one sample** — inspect exposure, clipping, shadows, white balance, noise, skin tone, and scene colour.
4. **Generate the recipe** — create a Darktable `.dtstyle` for one lighting group.
5. **Preview and verify** — render one sample with `darktable-cli` and revise before batching.
6. **Process approved selects** — batch matching light only and make lossless cuts from approved video.
7. **Crop, rename, and QA** — use Python for crops and dimensions; retain RAW/JPEG/XMP/export mapping.
8. **Package and deliver** — upload approved files, test the link, and record password or expiry.

## Adaptive Darktable example

For one representative Westfield image, the verified recipe used:

- Exposure: `+0.3 EV`
- Shadows: `+0.7 EV`
- Saturation: `110%`
- Output: automatic crop

These values are an example, not a universal preset. Each visibly different lighting group gets a new sample, recipe, and preview check.

Example export name: `20260727_westfield_beddybear_01.jpg`

## Safety model

- Originals remain read-only.
- Recipes, previews, and final exports stay separate.
- A failed sample returns to recipe adjustment before any batch run.
- Only files made under matching light share a recipe.
- Final files are checked before upload and handoff.

See [`SKILL.md`](SKILL.md) for the agent instructions and [`references/`](references/) for operational details.

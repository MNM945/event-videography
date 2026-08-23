---
name: event-videography
description: FrameOps is a safe, repeatable event-media workflow for ingest, review, adaptive Darktable RAW development, Python-based image operations, ffmpeg video processing, traceable naming, and cloud delivery. Use for event shoots, Darktable or darktable-cli, .dtstyle recipes, RAW/JPEG/XMP handling, selects, crops, batch exports, media archiving, and delivery.
---

# FrameOps

Run event-media work as a traceable sequence from protected camera files to verified delivery.

## Core rules

- Keep camera originals read-only.
- Write previews, recipes, edits, and exports to separate folders.
- Pair RAW, JPEG, XMP, recipe, and export names throughout the job.
- Test one representative RAW before processing a lighting group.
- Never reuse a recipe across visibly different light without a new sample.
- Verify outputs before batching or uploading.

## Read the relevant reference

- For the full production sequence, read [references/workflow.md](references/workflow.md).
- For adaptive Darktable recipes, read [references/darktable-recipes.md](references/darktable-recipes.md).
- For environment setup, read [references/environment.md](references/environment.md).
- Before delivery, read [references/delivery-checklist.md](references/delivery-checklist.md).

## Working sequence

1. Create a dated job folder and protect the source media.
2. Copy each card, preserve camera grouping, and record file ranges.
3. Generate review material and mark Keep, Trim, or Reject.
4. Inspect one representative RAW from each lighting group.
5. Generate a Darktable `.dtstyle` recipe for that group.
6. Render one preview with `darktable-cli`; revise until verified.
7. Batch only matching light, crop with Python, and process approved video with ffmpeg.
8. Rename exports with date, place, subject, and sequence while preserving source mapping.
9. Run QA, package approved files, upload, and record delivery details.

## Adaptive recipe rule

Treat recipe values as image-specific decisions, not a global event preset. An example sample may use `+0.3 EV` exposure, `+0.7 EV` shadows, `110%` saturation, and an automatic crop, but another lighting group must be analysed independently.

## Completion checks

- Originals are unchanged.
- Every export maps back to its source and recipe.
- The sample preview was approved before batching.
- Video head and tail frames were checked.
- Delivery names and dimensions are correct.
- The cloud link works and its password or expiry is recorded.

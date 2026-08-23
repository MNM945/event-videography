# Adaptive Darktable recipes

## Why recipes are adaptive

An event can contain daylight, stage light, mixed interiors, and deep shade. A single preset can flatten highlights, distort skin tone, or over-lift noise. FrameOps therefore generates a recipe from one representative RAW, verifies it, and applies it only to photographs made under matching light.

## Recipe loop

1. Group images by camera and lighting condition.
2. Select one representative RAW.
3. Inspect exposure, clipping, shadows, white balance, noise, skin tone, and scene colour.
4. Choose image-specific Darktable module values.
5. Save the values as a reusable `.dtstyle` for that group.
6. Render one preview with `darktable-cli`.
7. If the preview fails, adjust the recipe and rerun one sample.
8. Batch only after verification.

## Example, not a default

One Westfield daylight sample used:

- Exposure `+0.3 EV`
- Shadows `+0.7 EV`
- Saturation `110%`
- Automatic crop

The brighter sky and deep facade shadows needed a balanced lift without flattening billboard colour. A different venue or lighting state must be sampled again.

## Traceability

Keep the source, `.dtstyle`, preview, export, and mapping record in separate folders. The final name can be readable—such as `20260727_westfield_beddybear_01.jpg`—while the mapping record retains the original camera filename.

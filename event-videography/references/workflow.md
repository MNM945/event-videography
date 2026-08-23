# Camera file to cloud delivery

## 1. Set up and protect

- Create a dated project folder.
- Separate source, review, selects, recipes, previews, exports, rejects, and delivery.
- Copy each card into its camera folder and keep the camera files read-only.
- Record camera position and source file range.

## 2. Review and select

- Generate ffmpeg review frames or lightweight proxies.
- Record Keep, Trim, or Reject before editing.
- Keep rejects recoverable.

## 3. Analyse one sample

- Choose a representative RAW for each lighting group.
- Inspect exposure, highlight clipping, shadows, white balance, skin tone, noise, and scene colour.
- If the light changes, create a separate group.

## 4. Generate and verify the recipe

- Create a `.dtstyle` containing the selected Darktable module values.
- Render one separate preview with `darktable-cli`.
- Compare the preview with the source; revise until approved.
- Record the recipe used for that group.

## 5. Process approved selects

- Apply a verified recipe only to matching RAW files.
- Use Python for crop, resize, format, and export coordination.
- Use ffmpeg for approved video cuts and review outputs.
- Never overwrite source media.

## 6. Rename and QA

- Use `YYYYMMDD_place_subject_sequence.ext` for delivery exports.
- Preserve a mapping to the camera filename.
- Confirm dimensions, filenames, RAW/JPEG/XMP relationships, and output folders.
- Check the first and last frame of every delivered clip.

## 7. Package and deliver

- Collect approved files only.
- Upload the delivery folder and test the link.
- Record owner, password, expiry, and delivery date.

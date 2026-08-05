# Event Videography Workflow

> A complete end-to-end workflow for shooting and delivering live events — from pre-shoot setup to cloud delivery.
> Built around **Canon EOS 70D**, **MOV video + CR2 RAW photos**.

---

## Tools Required (All Installed)

| Tool | Version | Purpose |
|------|---------|---------|
| ffmpeg | latest | Video preview, trimming, frame extraction |
| ImageMagick | 7.1.2 | Batch image processing |
| darktable | 5.6.0 | RAW photo editing |
| darktable-cli | 5.6.0 | Batch apply styles via CLI |
| sqlite3 | latest | Inject `.dtstyle` into darktable DB |

---

## Workflow Overview

```
Phase 1  Pre-shoot       Venue scouting · Test shots · Parameter confirmation
Phase 2  On-site         Multi-camera naming · Live logging
Phase 3  Post-production
  3-A  Video culling     Per-second preview frames · AI review · Trash rejects
  3-B  Video clipping    Segment trimming · Head/tail trim · Batch processing
  3-C  Photo organizing  Renaming · CR2 + XMP sync · Rating-based filtering
  3-D  Photo retouching  darktable GUI + AI batch (dtstyle) · ImageMagick
  3-E  Photo cropping    Aspect ratio crop · Batch output
  3-F  Folder archiving  {photographer}-photo{N} naming convention
Phase 4  Cloud delivery  Pack · Upload · Share link
```

---

## Phase 1 — Pre-shoot

### Venue Checklist
```
[ ] Confirm event type (performance / wedding / corporate)
[ ] Assess lighting conditions (stage light / low light / outdoor)
[ ] Check if flash is permitted
[ ] Plan camera positions (camera01 / camera02 ...)
[ ] Arrive 30 minutes early for test shots
```

### Shooting Parameters

#### Video (MOV)

| Scene | Shutter | ISO | Aperture | Notes |
|-------|---------|-----|----------|-------|
| Indoor stage (tracking light) | 1/50 | 800–3200 | f/2.8 | 180° shutter rule |
| Indoor low light | 1/50 | 1600–6400 | f/1.8–2.8 | Watch for noise |
| Outdoor daytime | 1/100–1/200 | 100–400 | f/5.6–8 | Add ND filter |
| Outdoor golden hour | 1/50 | 400–1600 | f/2.8–4 | Warm tones |

#### Photo (CR2 RAW)

| Scene | Shutter | ISO | Aperture | Focus Mode |
|-------|---------|-----|----------|-----------|
| Action / candid | ≥1/200 | as needed | f/2.8 | AI Servo |
| Stage wide | 1/60–1/125 | as needed | f/5.6–8 | One Shot |
| Ceremony close-up | ≥1/250 | as needed | f/1.8–2.8 | One Shot |

### Test Shot AI Evaluation
```powershell
# Extract first frame, AI checks exposure / white balance / depth of field
ffmpeg -i "test_shot.MOV" -vframes 1 -q:v 2 "preview_test.jpg" -y
```

---

## Phase 2 — On-site

### Standard Folder Structure
```
2707/                         ← Named by event date
├── video/
│   ├── raw/                  ← Original MOV (READ ONLY — never edit)
│   └── cut/                  ← Trimmed clip output
├── photos/
│   ├── camera01/             ← Camera 1: CR2 + JPG
│   ├── camera02/             ← Camera 2: CR2 + JPG
│   ├── retouch/              ← Darktable export (before crop)
│   └── retouch_cropped/      ← Final delivery photos
└── _trash/                   ← Rejected shots (do not delete)
```

> ⚠️ **Never modify files in `raw/` directly.** All edits output to new folders.

---

## Phase 3 — Post-production

### 3-A Video Culling

**Extract 1 frame per second for AI review:**
```powershell
$videoDir = "C:\...\2707\video\raw"
$outDir   = "C:\...\previews"
New-Item $outDir -ItemType Directory -Force | Out-Null

foreach ($file in Get-ChildItem $videoDir -Filter *.MOV) {
    $dest = Join-Path $outDir $file.BaseName
    New-Item $dest -ItemType Directory -Force | Out-Null
    ffmpeg -i $file.FullName -vf fps=1 -q:v 2 "$dest\thumb%03d.jpg" -y 2>$null
}
```

| Duration | Recommended FPS | Notes |
|----------|----------------|-------|
| < 30s | fps=1 | 1 frame/sec |
| 1–5 min | fps=0.5 | 1 frame/2s |
| > 5 min | fps=0.1 | 1 frame/10s |

**Decision rules:**
- ✅ Keep: stable footage, clear subject, no duplicates
- ❌ Reject → move to `_trash/`: blurry, badly exposed, fully duplicated
- ✂️ Trim: good content but bad head/tail → go to 3-B

---

### 3-B Video Clipping

> All output goes to `video/cut/` — never overwrite `raw/`.

**Lossless single clip:**
```powershell
ffmpeg -i "raw\MVI_9502.MOV" -ss 00:00:05 -to 00:00:28 -c copy "cut\clip_01.MOV" -y
```

| Flag | Description |
|------|-------------|
| `-ss` | Start time (HH:MM:SS or seconds) |
| `-to` | End time (absolute) |
| `-t` | Duration (relative) |
| `-c copy` | **Lossless** stream copy — no re-encode |
| `-c:v libx264 -crf 18` | Re-encode for frame-accurate cuts |

**Batch trim table:**
```powershell
$tasks = @(
    @("MVI_9502.MOV", "00:00:05", "00:00:28", "clip_01.MOV"),
    @("MVI_9519.MOV", "00:00:00", "00:00:45", "clip_02.MOV")
)
$raw = "C:\...\video\raw"; $cut = "C:\...\video\cut"
foreach ($t in $tasks) {
    ffmpeg -i "$raw\$($t[0])" -ss $t[1] -to $t[2] -c copy "$cut\$($t[3])" -y
}
```

**Verify head/tail frames:**
```powershell
ffmpeg -i "cut\clip_01.MOV" -vframes 1 -q:v 2 "verify_start.jpg" -y
ffmpeg -i "cut\clip_01.MOV" -sseof -1 -vframes 1 -q:v 2 "verify_end.jpg" -y
```

---

### 3-C Photo Organizing

**Rename to `{camera}_{imgN}` + sync CR2 + XMP:**
```powershell
$dir = "C:\...\photos\retouch"; $prefix = "camera01"; $i = 1
Get-ChildItem $dir -Filter *.jpg | Sort-Object Name | ForEach-Object {
    Rename-Item $_.FullName "$dir\${prefix}_img${i}.jpg"
    $cr2 = $_.FullName -replace '\.jpg$', '.CR2'
    if (Test-Path $cr2) { Rename-Item $cr2 "$dir\${prefix}_img${i}.CR2" }
    $xmp = $_.FullName -replace '\.jpg$', '.jpg.xmp'
    if (Test-Path $xmp) { Rename-Item $xmp "$dir\${prefix}_img${i}.jpg.xmp" }
    $i++
}
```

**Filter by Darktable star rating:**
```powershell
# Find all 5-star photos after rating in Darktable
Get-ChildItem $dir -Filter *.xmp | ForEach-Object {
    if ((Get-Content $_.FullName -Raw) -match 'xmp:Rating="5"') { Write-Host $_.Name }
}
```

---

### 3-D Photo Retouching

#### Tool Comparison

| Tool | Best For | Control |
|------|----------|---------|
| **Darktable GUI** | Precise edits, masks, full RAW pipeline | You adjust, AI advises |
| **darktable-cli** | Batch apply a saved style to all photos | AI runs directly |
| **ImageMagick** | Quick batch exposure / resize / watermark | AI runs directly |

#### AI-generated `.dtstyle` (No GUI Required)

The AI can **directly generate and inject a `.dtstyle`** into darktable's database, then apply it via CLI — no need to open Darktable.

```
You describe the style →
AI encodes params (little-endian hex) →
sqlite3 writes to data.db →
darktable-cli --style "style_name" applies to batch →
AI reviews output via view_file
```

```powershell
# Apply a style by name (AI injects it first)
$dtcli = "C:\Program Files\darktable\bin\darktable-cli.exe"
Get-ChildItem "C:/path/to/retouch" -Filter *.jpg | ForEach-Object {
    & $dtcli $_.FullName --style "event_activity_base" --style-overwrite "C:/path/to/output"
}
```

> ⚠️ Output path must use **forward slashes** (`C:/Users/...`) — darktable-cli drops backslashes.

#### dtstyle File Locations

```
User styles (your own):    C:\Users\admin\AppData\Local\darktable\styles\
System styles (read-only): C:\Program Files\darktable\share\darktable\styles\
darktable database:        C:\Users\admin\AppData\Local\darktable\data.db
```

#### Key Darktable Parameters (Manual Editing)

**Exposure strategy — compress highlights, lift shadows:**
```
Exposure:         +0.20 ~ +0.40 EV
Highlights:       -45 ~ -65        ← protect sky / screens
Shadows:          +50 ~ +70        ← lift crowds / architecture
White point:      +5 ~ +15
Black point:      -5 ~ -12
```

**Clarity / Atmosphere:**
```
Clarity:          +5 ~ +10
Dehaze:           +2 ~ +5
Vibrance:         +8 ~ +15
Saturation:       0 (use vibrance instead)
```

**Noise reduction & sharpening:**
```
Luminance NR:     15 ~ 25
Chroma NR:        25
Detail:           50
Sharpen amount:   35 ~ 50   radius: 0.8 ~ 1.0   masking: 60 ~ 80
```

**Local adjustments (masks):**

| Area | Module | Values |
|------|--------|--------|
| Sky | graduated density | Density 0.6–0.9, compress highlights |
| Foreground | graduated density (reversed) | +0.35–0.6 EV, shadows +30–50 |
| Trees / dark areas | brush mask | +0.15–0.3 EV, NR +10–20 |
| Rotation | rotate and perspective | drag `angle` slider |
| Crop | crop module | lock aspect ratio |

#### ImageMagick Batch (AI-executable)

```powershell
$src = "C:\...\retouch"; $dst = "C:\...\retouch_processed"
New-Item $dst -ItemType Directory -Force | Out-Null
Get-ChildItem $src -Filter *.jpg | ForEach-Object {
    magick $_.FullName `
        -modulate 108 `                 # brightness +8%
        -sigmoidal-contrast 3,60% `     # compress highlights
        -brightness-contrast 3,-5 `
        -unsharp 0x1+0.5+0.05 `         # light sharpen
        "$dst\$($_.Name)"
}
```

---

### 3-E Photo Cropping

```powershell
# Batch center-crop to 16:9
$src = "C:\...\retouch"; $dst = "C:\...\retouch_cropped"
$w = 1920; $h = 1080
Get-ChildItem $src -Filter *.jpg | ForEach-Object {
    ffmpeg -i $_.FullName -vf "crop=${w}:${h}" "$dst\$($_.Name)" -y 2>$null
}
```

| Use Case | Ratio | ffmpeg param |
|----------|-------|-------------|
| Video thumbnail / banner | 16:9 | `crop=1920:1080` |
| Vertical / Reels | 9:16 | `crop=1080:1920` |
| Square / Social | 1:1 | `crop=min(iw\,ih):min(iw\,ih)` |
| Portrait | 3:4 | `crop=iw:iw*4/3` |

> Always preview one frame before batch: `ffmpeg -i input.jpg -vf "crop=1920:1080" preview.jpg -y`

---

### 3-F Folder Archiving

Naming convention: `{photographer}-photo{N}`

```powershell
Rename-Item "C:\...\04Kingslac_Photography" "Kingslac-photo4"
```

---

## Phase 4 — Cloud Delivery

### Pack & Compress

```powershell
# PowerShell built-in (small batches)
Compress-Archive -Path "C:\...\2707" -DestinationPath "C:\...\2707_delivery.zip"

# 7-Zip split volumes (Baidu limit: 4GB per file)
& "C:\Program Files\7-Zip\7z.exe" a -v3900m "C:\...\2707_delivery.7z" "C:\...\2707\*"
```

### Upload Options

#### Baidu Netdisk (BaiduPCS-Go)
```powershell
BaiduPCS-Go upload "C:\...\2707" /event-media/2707_eventname
```

#### Alibaba Cloud Drive (WebDAV mounted as Z:)
```powershell
Copy-Item "C:\...\2707" -Destination "Z:\event-media\2707_eventname" -Recurse
```

#### Google Drive (rclone — recommended for international clients)
```powershell
# First-time setup: rclone config → choose Google Drive → authorize
rclone copy "C:\...\2707" "gdrive:event-media/2707_eventname" --progress

# Generate shareable link
rclone link "gdrive:event-media/2707_eventname"
```

> 💡 rclone also supports Baidu, OneDrive, Dropbox — one config, unified commands.

### Manual Upload Order
1. Create folder: `event-media/{date}_{event-name}`
2. `video/cut/` — edited clips
3. `photos/retouch_cropped/` or `retouch/` — delivery photos
4. If client needs RAW: `video/raw/` + `photos/camera0X/`

### Share Settings
```
[ ] Baidu / Aliyun: set expiry 7–30 days, access password 4–6 digits
[ ] Google Drive: "Anyone with the link can view", optional expiry date
[ ] Send link + password to client
[ ] Log to delivery record
```

---

## Full Checklist

```
=== Pre-shoot ===
[ ] Scout venue, note lighting conditions
[ ] Arrive 30 min early, test shots
[ ] AI evaluates test frame (exposure / WB / depth of field)
[ ] Lock parameters, brief camera crew

=== On-site ===
[ ] Create standard folder structure (date/video/raw, photos/camera0X)
[ ] Assign camera positions (camera01=front, camera02=side)
[ ] Mark key moments (Canon 70D: SET button)

=== Post-production ===
[ ] Import to video/raw/
[ ] ffmpeg generate preview frames → AI review → move rejects to _trash
[ ] Trim marked segments → output to video/cut/ → verify head/tail frames
[ ] Rename photos to camera0X_imgN, sync CR2 + XMP
[ ] Darktable GUI: refine one sample → export .dtstyle
[ ] AI: darktable-cli batch apply style → review output
[ ] ImageMagick: batch fine-tune (exposure / resize / watermark)
[ ] Crop photos → retouch_cropped/ (preview one frame first)
[ ] Archive folders: {photographer}-photo{N}

=== Cloud Delivery ===
[ ] Verify all delivery content is complete
[ ] Pack with 7-Zip if needed (split volumes < 4GB)
[ ] Upload to cloud, create event-specific folder
[ ] Generate share link + password (7–30 day expiry)
[ ] Send to client, log delivery info
```

---

## FAQ

**Q: Does video trimming lose quality?**
`-c copy` is lossless stream copy — no re-encode, instant. Only use `-c:v libx264 -crf 18` when you need frame-accurate cuts.

**Q: Where do `.dtstyle` files go?**
Place in `C:\Users\admin\AppData\Local\darktable\styles\` and restart Darktable — it appears automatically. Or use `styles panel → import`. `darktable-cli` accepts any path via `--style`.

**Q: Can AI generate a `.dtstyle` without me opening Darktable?**
Yes. AI encodes module parameters (exposure, filmicrgb, colorbalancergb) as little-endian hex, injects them into `data.db` via sqlite3, then `darktable-cli` applies the style by name. Fully verified.

**Q: darktable-cli not found?**
Add to PATH: `C:\Program Files\darktable\bin\` — or use the full path in scripts.

**Q: ImageMagick vs darktable-cli — which to use?**
- `darktable-cli`: apply a full style (including masks and precise adjustments), faithful to GUI result
- `ImageMagick`: fast batch for simple ops (exposure, crop, resize, watermark, format conversion)

**Q: Sort photos from multiple cameras by timestamp?**
```powershell
# Requires ExifTool
exiftool "-FileName<DateTimeOriginal" -d "event_%Y%m%d_%H%M%S%%-c.%%e" /path/to/dir
```

**Q: Baidu file over 4GB?**
7-Zip split: `-v3900m` makes 3.9GB volumes. Client downloads all parts into same folder and extracts normally.

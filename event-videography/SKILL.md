---
name: event-videography
description: >
  线下活动摄像完整工作流，覆盖从前期准备到云盘交付的全流程，
  包含 AI 实时联动修图（darktable-cli / ImageMagick）。
  触发关键词：活动拍摄、试拍、参数设置、视频筛选、视频裁剪、
  照片修图、Darktable、dtstyle、ImageMagick、darktable-cli、
  照片裁剪、retouch整理、camera命名、素材归档、云盘上传、
  百度网盘、aliyundrive、XMP、Rating、批量导出。
---

# 线下活动摄像 — 完整工作流 Skill

适用场景：演出、婚礼、企业活动等线下拍摄。  
设备基准：Canon EOS 70D，素材格式 MOV 视频 + CR2/JPG 照片。  
**本机已装工具：** ffmpeg、ImageMagick 7.1.2、darktable 5.6.0（含 darktable-cli）

---

## 环境说明（本机路径，勿改）

```
darktable-cli   C:\Program Files\darktable\bin\darktable-cli.exe
darktable PATH  已加入用户 PATH，新终端直接用 darktable-cli
dtstyle 用户目录 C:\Users\admin\AppData\Local\darktable\styles\
dtstyle 系统目录 C:\Program Files\darktable\share\darktable\styles\（只读）
ImageMagick     magick（直接在 PowerShell 用）
ffmpeg          ffmpeg（直接在 PowerShell 用）
Darktable XMP   每张图同目录的 .jpg.xmp 或 .CR2.xmp
```

---

## 总览：全流程阶段

```
阶段一  前期准备
  1-A  场地勘察 & 试拍清单
  1-B  参数选择（视频 + 照片）
  1-C  试拍 AI 评估（ffmpeg 提取首帧 → 分析曝光）

阶段二  现场拍摄
  2-A  标准目录结构
  2-B  多机位记录规范

阶段三  素材整理
  3-A  视频筛选（ffmpeg 每秒预览 + carousel 报告 + AI 决策）
  3-B  视频裁剪（ffmpeg 片段截取 / 批量）
  3-C  照片整理（retouch 重命名 / CR2+XMP 同步）
  3-D  照片修图（Darktable GUI + AI 联动 / ImageMagick 批量）
  3-E  照片裁剪（ffmpeg/ImageMagick 比例裁切 / 批量输出）
  3-F  文件夹归档（{摄影师}-photo{N} 命名）

阶段四  云盘交付
  4-A  交付前核查
  4-B  打包压缩
  4-C  上传 & 共享
```

---

## 阶段一：前期准备

### 1-A 场地勘察 & 试拍清单

```
[ ] 确认活动类型（演出 / 婚礼 / 企业）
[ ] 了解灯光条件（强光 / 弱光 / 舞台追光）
[ ] 确认是否允许闪光灯
[ ] 规划机位数量与站位（camera01 / camera02 ...）
[ ] 到场提前 30 分钟完成试拍
```

### 1-B 试拍参数选择

#### 视频参数（MOV）

| 场景 | 快门速度 | ISO | 光圈 | 备注 |
|------|---------|-----|------|------|
| 室内舞台（追光）| 1/50 | 800-3200 | f/2.8 | 180°快门法则 |
| 室内弱光 | 1/50 | 1600-6400 | f/1.8-2.8 | 注意噪点 |
| 室外白天 | 1/100-1/200 | 100-400 | f/5.6-8 | ND 滤镜降曝 |
| 室外黄昏 | 1/50 | 400-1600 | f/2.8-4 | 黄金时段 |

#### 照片参数（CR2 RAW）

| 场景 | 快门速度 | ISO | 光圈 | 对焦模式 |
|------|---------|-----|------|---------|
| 人物抓拍 | ≥1/200 | 按需 | f/2.8 | AI Servo |
| 舞台全景 | 1/60-1/125 | 按需 | f/5.6-8 | One Shot |
| 仪式特写 | ≥1/250 | 按需 | f/1.8-2.8 | One Shot |

### 1-C 试拍 AI 评估

```powershell
# 提取试拍视频首帧，AI 检查曝光/白平衡/噪点
ffmpeg -i "试拍路径.MOV" -vframes 1 -q:v 2 "preview_test.jpg" -y
# → 用 view_file 查看，评估后告知摄像师锁定参数
```

---

## 阶段二：现场拍摄规范

### 2-A 标准目录结构

```
2707/                         ← 活动日期命名
├── video/
│   ├── raw/                  ← 原始 MOV（只读，不直接修改）
│   └── cut/                  ← 裁剪输出
├── photos/
│   ├── camera01/             ← 相机1 原始 CR2 + JPG
│   ├── camera02/             ← 相机2 原始 CR2 + JPG
│   ├── retouch/              ← Darktable 修图后导出
│   └── retouch_cropped/      ← 裁剪后最终交付
└── _trash/                   ← 废片暂存（不直接删除）
```

> [!IMPORTANT]
> 原始素材永远不修改原文件，所有操作输出到新目录。

### 2-B 现场记录

- 记录机位分工（camera01=舞台正面，camera02=侧面）
- 重要时刻打标（Canon 70D 按 SET 键）
- 备电：拍摄 > 2 小时须备用电池

---

## 阶段三：素材整理

### 3-A 视频筛选

**列出素材**
```powershell
Get-ChildItem "路径\video\raw" -Filter *.MOV |
    Select-Object Name, @{N="MB";E={[math]::Round($_.Length/1MB,1)}}
```

**ffmpeg 批量提取每秒预览帧**
```powershell
$videoDir = "C:\...\2707\video\raw"
$outDir   = "C:\Users\admin\.gemini\antigravity\brain\<对话ID>\previews"
New-Item $outDir -ItemType Directory -Force | Out-Null

foreach ($file in Get-ChildItem $videoDir -Filter *.MOV) {
    $dest = Join-Path $outDir $file.BaseName
    New-Item $dest -ItemType Directory -Force | Out-Null
    ffmpeg -i $file.FullName -vf fps=1 -q:v 2 "$dest\thumb%03d.jpg" -y 2>$null
}
```

| 视频时长 | 建议 fps | 说明 |
|---------|---------|------|
| < 30 秒 | fps=1 | 每秒一帧 |
| 1–5 分钟 | fps=0.5 | 每 2 秒一帧 |
| > 5 分钟 | fps=0.1 | 每 10 秒一帧 |

**生成 carousel 预览报告**
```powershell
$md = "# 视频预览报告`n`n"
foreach ($dir in Get-ChildItem $outDir -Directory) {
    $frames = Get-ChildItem $dir.FullName -Filter *.jpg
    $md += "## $($dir.Name)（$($frames.Count) 帧）`n````carousel`n"
    $first = $true
    foreach ($f in $frames) {
        if (-not $first) { $md += "<!-- slide -->`n" }
        $first = $false
        $md += "![$($f.Name)]($($f.FullName -replace '\\','/'))`n"
    }
    $md += "````n`n"
}
Set-Content "$outDir\..\video_previews.md" $md -Encoding UTF8
```

**AI 审阅决策**
- ✅ 保留：画面稳定、主体清晰、内容不重复
- ❌ 废片：严重模糊、曝光失误、纯重复
- ✂️ 需裁剪：前后有废段，中间有用 → 进入 3-B

**废片移 _trash**
```powershell
$trash = "C:\...\2707\_trash"
New-Item $trash -ItemType Directory -Force | Out-Null
$toTrash = @("MVI_9498.MOV", "MVI_9517.MOV")
foreach ($n in $toTrash) { Move-Item (Join-Path $videoDir $n) $trash }
```

---

### 3-B 视频裁剪

> [!IMPORTANT]
> 所有输出到 `video/cut/`，不修改 raw/ 原文件。

**单段截取（无损，推荐）**
```powershell
ffmpeg -i "raw\MVI_9502.MOV" -ss 00:00:05 -to 00:00:28 -c copy "cut\clip_01.MOV" -y
```

| 参数 | 说明 |
|------|------|
| `-ss` | 开始时间（HH:MM:SS 或秒数） |
| `-to` | 结束时间（绝对值）|
| `-t` | 持续时长（相对值）|
| `-c copy` | 无损流复制，极快 |
| `-c:v libx264 -crf 18` | 精确到帧时重编码 |

**批量裁剪任务表**
```powershell
$dt = @(
    @("MVI_9502.MOV", "00:00:05", "00:00:28", "clip_01.MOV"),
    @("MVI_9519.MOV", "00:00:00", "00:00:45", "clip_02.MOV"),
    @("MVI_9551.MOV", "00:00:12", "00:01:30", "clip_03.MOV")
)
$raw = "C:\...\video\raw"; $cut = "C:\...\video\cut"
New-Item $cut -ItemType Directory -Force | Out-Null
foreach ($t in $dt) {
    ffmpeg -i "$raw\$($t[0])" -ss $t[1] -to $t[2] -c copy "$cut\$($t[3])" -y
    Write-Host "完成：$($t[3])"
}
```

**裁剪后验证**
```powershell
$clip = "cut\clip_01.MOV"
ffmpeg -i $clip -vframes 1 -q:v 2 "verify_start.jpg" -y
ffmpeg -i $clip -sseof -1 -vframes 1 -q:v 2 "verify_end.jpg" -y
```

---

### 3-C 照片整理与重命名

**命名规范：** `{相机前缀}_img{序号}.jpg / .CR2 / .jpg.xmp`

```powershell
$retouchDir = "C:\...\photos\retouch"
$prefix     = "camera02"
$counter    = 1

$jpgs = Get-ChildItem $retouchDir -Filter *.jpg | Sort-Object Name
foreach ($jpg in $jpgs) {
    Rename-Item $jpg.FullName "$retouchDir\${prefix}_img${counter}.jpg"

    $cr2 = $jpg.FullName -replace '\.jpg$', '.CR2'
    if (Test-Path $cr2) { Rename-Item $cr2 "$retouchDir\${prefix}_img${counter}.CR2" }

    $xmp = $jpg.FullName -replace '\.jpg$', '.jpg.xmp'
    if (Test-Path $xmp) { Rename-Item $xmp "$retouchDir\${prefix}_img${counter}.jpg.xmp" }

    $counter++
}
```

**用 XMP Rating 标记筛选（在 Darktable 里打星后）**
```powershell
# 找出所有 5 星照片（Rating=5），供后续优先处理
Get-ChildItem $retouchDir -Filter *.xmp | ForEach-Object {
    $c = Get-Content $_.FullName -Raw
    if ($c -match 'xmp:Rating="5"') { Write-Host $_.Name }
}
```

---

### 3-D 照片修图

#### 工具说明

| 工具 | 用途 | 控制方式 |
|------|------|---------|
| **Darktable GUI** | 精细调色，蒙版，RAW 完整处理 | 截图 → AI 给参数 → 你调 |
| **darktable-cli** | 批量应用已调好的样式 | AI 直接跑命令 |
| **ImageMagick** | 批量曝光/色调/裁剪/水印 | AI 直接跑命令 |

#### dtstyle 文件管理

```
用户样式目录（自己的）：
C:\Users\admin\AppData\Local\darktable\styles\

系统样式目录（只读）：
C:\Program Files\darktable\share\darktable\styles\
```

**导入方式（任选一）：**
- Darktable GUI：暗房 → styles 面板 → import → 选 `.dtstyle`
- 直接复制 `.dtstyle` 到用户样式目录，重启 Darktable 自动出现
- darktable-cli 可直接指定任意路径，无需放固定目录

#### AI 直接生成 .dtstyle（无需 GUI 精调）

AI 可以根据你描述的需求，**直接编写并生成 `.dtstyle` 文件**，然后立刻用 darktable-cli 批量应用。无需打开 Darktable GUI。

**能自动生成的模块（参数为明文 hex，AI 可直接编码）：**

| 模块 | 能控制的参数 |
|------|------------|
| `exposure` | 曝光 EV 值、黑场 |
| `temperature` | 色温 K 值、色调 |
| `colorbalancergb` | 全局饱和度、亮度、对比度 |
| `sigmoid` / `filmicrgb` | 影调映射（需借用现有样式参数） |

**生成流程：**
```
你告诉 AI：
  "帮我生成一个活动修图样式：
   曝光 +0.3 EV，稍微压高光，
   自然饱和度提升，色温偏暖"
        ↓
AI 编码参数 → 写入 .dtstyle → 放入用户样式目录
        ↓
darktable-cli 批量应用到整批照片
        ↓
AI 用 view_file 抽查输出结果
```

**样式目录（AI 会自动写入这里）：**
```
C:\Users\admin\AppData\Local\darktable\styles\
```

**参数编码说明（AI 内部机制）：**
- exposure 等模块参数为小端序 float/int 直接拼接成 hex 字符串
- gz 压缩模块（如 filmic）从现有系统样式借用并组合
- 写入后可直接被 darktable-cli 和 Darktable GUI 读取

#### AI 联动工作流（需要 GUI 精调时）

```
1. 你在 Darktable GUI 精调一张样片
        ↓
2. 截图发 AI → AI 分析并给出具体模块参数
        ↓
3. 调好后从 Darktable 导出为 .dtstyle（样式面板 → 右键 → export）
        ↓
4. AI 用 darktable-cli 批量应用到其余照片
        ↓
5. AI 用 ImageMagick 做最终微调（尺寸/水印/格式）
```

#### darktable-cli 批量应用样式

```powershell
$dtcli  = "C:\Program Files\darktable\bin\darktable-cli.exe"
$style  = "C:\path\to\你的样式.dtstyle"   # 任意路径均可
$src    = "C:\...\photos\retouch"
$dst    = "C:\...\photos\retouch_exported"
New-Item $dst -ItemType Directory -Force | Out-Null

Get-ChildItem $src -Filter *.jpg | ForEach-Object {
    & $dtcli $_.FullName --style $style --style-overwrite "$dst\$($_.Name)"
    Write-Host "导出：$($_.Name)"
}
```

#### Darktable 手动调色参数（GUI 操作）

**镜头校正（第一步）**
```
勾选"移除色差"
勾选"启用配置文件校正"
```

**白平衡**
```
色温：+200 ～ +400 K（稍偏暖）
色调：向洋红 +2 ～ +5
```

**基础明暗（核心 — 压高光 + 提阴影）**
```
曝光：        +0.20 ～ +0.40
高光：        -45 ～ -65     ← 保护天空/广告屏
阴影：        +50 ～ +70     ← 提出人群/建筑
白色色阶：    +5 ～ +15
黑色色阶：    -5 ～ -12
```

**快速一套（批量套用起点）**
```
曝光 +0.30  对比度 +5   高光 -55    阴影 +60
白色 +10    黑色 -8     纹理 +5     清晰度 +8
去朦胧 +3   自然饱和度 +12   明亮度降噪 20   锐化 40   锐化蒙版 70
```

**局部调整**

底部前景（Darktable：搜索 `graduated density`）
```
density：0.6 ～ 0.9 EV   hardness：20%～40%
渐变线：放在广告屏顶部，天空在压暗侧
曝光：+0.35 ～ +0.60      阴影：+30 ～ +50
渐变方向反了 → rotation 转 180°
```

> [!CAUTION]
> 已完全剪裁（纯白）的区域降曝光只会变灰，无法恢复细节。
> 红色过曝警告是提示层，暂时关掉看真实效果再开启检查。

树木/暗部（画笔）
```
曝光 +0.15～+0.30   阴影 +30～+50   降噪 +10～+20（提暗部必须补）
```

天空/广告屏（上方渐变）
```
高光 -20～-40   白色 -5～-15   去朦胧 +3
```

**降噪 & 锐化**
```
明亮度降噪 15～25   颜色降噪 25   细节 50
锐化数量 35～50     半径 0.8～1.0  蒙版 60～80
Alt+拖动蒙版：只锐化建筑/广告屏边缘，不锐化天空
```

**旋转 & 透视（Darktable 模块名）**
```
旋转：搜索 rotate and perspective → 拖 angle 滑块
裁剪：搜索 crop → 拖四角，aspect ratio 锁比例
垂直：引导式变换沿建筑竖线画参考线，垂直 +3～+8
```

**批量导出（Darktable GUI）**
```
选中所有图片（顶部显示 N images selected of N）
右侧 export 面板：
  格式：JPEG (8-bit)
  质量：90～95（不用 100）
  chroma subsampling：4:4:4
  文件名：$(FILE_NAME)
  输出：Desktop/export/
点击 start export（在 style none 正下方）
```

> [!TIP]
> `start batch export` 灰色 = 没配多预设，忽略它，用上方 `start export` 即可批量导出。

#### ImageMagick 批量处理

```powershell
# 批量提亮 + 压高光（AI 可直接执行）
$src = "C:\...\retouch"; $dst = "C:\...\retouch_processed"
New-Item $dst -ItemType Directory -Force | Out-Null
Get-ChildItem $src -Filter *.jpg | ForEach-Object {
    magick $_.FullName `
        -modulate 108 `                    # 亮度 +8%
        -sigmoidal-contrast 3,60% `        # 压高光
        -brightness-contrast 3,-5 `        # 微调
        -unsharp 0x1+0.5+0.05 `            # 轻微锐化
        "$dst\$($_.Name)"
    Write-Host "处理：$($_.Name)"
}
```

**常见错误速查**

| 问题 | 解决 |
|------|------|
| 提阴影后噪点多 | 局部降噪 +15～25 |
| 广告屏颜色过艳 | 饱和度保持 0，只用自然饱和度 |
| 树叶边缘硬 | 清晰度 ≤ +12，去朦胧 ≤ +6 |
| 天空压暗后变灰 | 用 CR2 原片，JPG 无法恢复已剪裁高光 |
| 渐变方向反了 | rotation 转 180° |

---

### 3-E 照片裁剪

> [!IMPORTANT]
> 输出到 `retouch_cropped/`，不覆盖原 retouch 文件。

**ffmpeg 批量居中裁切**
```powershell
$src = "C:\...\retouch"; $dst = "C:\...\retouch_cropped"
$w = 1920; $h = 1080
New-Item $dst -ItemType Directory -Force | Out-Null
Get-ChildItem $src -Filter *.jpg | ForEach-Object {
    ffmpeg -i $_.FullName -vf "crop=${w}:${h}" "$dst\$($_.Name)" -y 2>$null
}
```

**ImageMagick 裁剪 + 缩放**
```powershell
Get-ChildItem $src -Filter *.jpg | ForEach-Object {
    magick $_.FullName -gravity Center -crop 16:9+0+0 -resize 1920x1080 "$dst\$($_.Name)"
}
```

**常用比例**

| 用途 | 比例 | ffmpeg 参数 |
|------|------|------------|
| 横版视频封面 | 16:9 | `crop=1920:1080` |
| 竖版短视频 | 9:16 | `crop=1080:1920` |
| 正方形社交 | 1:1 | `crop=min(iw\,ih):min(iw\,ih)` |
| 证件照/头像 | 3:4 | `crop=iw:iw*4/3` |

**先预览一张再批量**
```powershell
ffmpeg -i "retouch\camera02_img1.jpg" -vf "crop=1920:1080" "crop_preview.jpg" -y
# view_file 查看确认构图，再批量执行
```

---

### 3-F 摄影文件夹归档命名

规范：`{摄影师}-photo{期数}`

```powershell
# 重命名单个
Rename-Item "C:\Users\admin\Downloads\04Kingslac_Photography" "Kingslac-photo4"

# 批量重命名
$i = 1
Get-ChildItem "C:\Users\admin\Downloads" -Directory -Filter "*Photography*" |
    Sort-Object Name | ForEach-Object {
        Rename-Item $_.FullName "Kingslac-photo$i"; $i++
    }
```

---

## 阶段四：云盘交付

### 4-A 交付前核查

```
[ ] 保留视频已确认，废片已移入 _trash
[ ] 需裁剪的视频已输出到 video/cut/，首尾帧已验证
[ ] retouch 照片已按 camera0X_imgN 重命名（JPG/CR2/XMP 同步）
[ ] 照片修图已完成（darktable-cli 批量导出 或 Darktable GUI 导出）
[ ] 照片裁剪已输出到 retouch_cropped/（如需要）
[ ] 文件夹按日期/活动命名（如 20260727_演出）
[ ] CR2/XMP 文件按客户需求决定是否打包
```

### 4-B 打包压缩

```powershell
# PowerShell 内置（小批量）
Compress-Archive -Path "C:\...\2707" -DestinationPath "C:\...\2707_交付.zip"

# 7-Zip 分卷（百度网盘单文件 < 4GB）
& "C:\Program Files\7-Zip\7z.exe" a -v3900m "C:\...\2707_交付.7z" "C:\...\2707\*"
```

### 4-C 云盘上传 / Cloud Upload

#### 百度网盘（BaiduPCS-Go）
```powershell
BaiduPCS-Go upload "C:\...\2707" /活动素材/2707_活动名
```

#### 阿里云盘（WebDAV 挂载为 Z:）
```powershell
Copy-Item "C:\...\2707" -Destination "Z:\活动素材\2707_活动名" -Recurse
```

#### Google Drive（rclone，推荐用于国际客户）
```powershell
# 首次配置：rclone config → 选 Google Drive → 授权
# 之后直接上传：
rclone copy "C:\...\2707" "gdrive:活动素材/2707_活动名" --progress

# 生成共享链接（需安装 rclone）
rclone link "gdrive:活动素材/2707_活动名"
```

> [!TIP]
> rclone 也支持百度网盘、OneDrive、Dropbox，配置一次后命令统一。

#### 浏览器手动上传顺序 / Manual Upload Order
1. 建立文件夹 `活动素材/{日期}_{活动名}`
2. `video/cut/`（裁剪后片段 / edited clips）
3. `photos/retouch_cropped/` 或 `retouch/`（交付照片 / delivery photos）
4. 如客户需要原始素材：`video/raw/` + `photos/camera0X/`

#### 共享设置 / Share Settings
```
[ ] 百度/阿里：有效期 7-30 天，访问密码 4-6 位
[ ] Google Drive：设为「知道链接的人可查看」，可设过期日期
[ ] 链接 + 密码发给客户 / Send link + password to client
[ ] 记录到交付日志 / Log to delivery record
```

---

## 完整流程一览清单

```
=== 前期准备 ===
[ ] 场地勘察，记录灯光环境
[ ] 提前 30 分钟到场试拍
[ ] ffmpeg 提取试拍首帧 → AI 评估曝光/白平衡/景深
[ ] 确认参数，摄像师锁定设置

=== 现场拍摄 ===
[ ] 建立标准目录（日期/video/raw, photos/camera0X）
[ ] 记录机位分工（camera01=正面，camera02=侧面）
[ ] 重要时刻打标（Canon 70D SET 键）

=== 素材整理 ===
[ ] 视频导入 video/raw/
[ ] ffmpeg 生成预览帧 → AI 审阅 → 废片移 _trash
[ ] ✂️ 片段裁剪 → 输出到 video/cut/ → 首尾帧验证
[ ] retouch 照片按 camera0X_imgN 重命名，CR2+XMP 同步
[ ] Darktable GUI 精调样片 → 截图发 AI 辅助 → 导出 .dtstyle
[ ] darktable-cli 批量应用样式 → 导出到 retouch_exported/
[ ] 按需用 ImageMagick 批量微调（曝光/色温/尺寸）
[ ] 照片裁剪输出到 retouch_cropped/（先预览一张确认构图）
[ ] 文件夹按 {摄影师}-photo{N} 归档

=== 云盘交付 ===
[ ] 核查交付内容完整
[ ] 按需打包压缩（7-Zip 分卷 < 4GB/卷）
[ ] 上传至云盘，建立活动专属文件夹
[ ] 生成共享链接 + 密码（7-30 天有效）
[ ] 发给客户，记录交付信息
```

---

## 常见问题

### Q：darktable-cli 报错"找不到命令"？

PATH 未包含 Darktable bin 目录。已加入，重新打开终端生效。  
或用全路径：`C:\Program Files\darktable\bin\darktable-cli.exe`

### Q：.dtstyle 放哪里 Darktable 能识别？

放入 `C:\Users\admin\AppData\Local\darktable\styles\`，重启 Darktable 自动出现。  
或通过 styles 面板 → import 导入任意路径的 .dtstyle。  
darktable-cli 可直接用 `--style 任意路径\文件.dtstyle`，无需放固定目录。

### Q：视频裁剪后画质损失？

`-c copy` 无损流复制，不重新编码，速度极快。  
需要精确到非关键帧时才用 `-c:v libx264 -crf 18`。

### Q：XMP Rating 怎么用于批量筛选？

在 Darktable 里给照片打 1-5 星，AI 读 XMP 文件里的 `xmp:Rating` 字段筛出特定星级，再批量处理。

### Q：ImageMagick 和 darktable-cli 分别适合什么？

darktable-cli：应用完整调色样式（包括蒙版和精细调整），忠实还原 GUI 效果。  
ImageMagick：快速批量做简单调整（曝光/裁剪/缩放/水印/格式转换），速度更快。

### Q：多相机照片按时间戳合并排序？

```powershell
# 需要安装 ExifTool
exiftool "-FileName<DateTimeOriginal" -d "event_%Y%m%d_%H%M%S%%-c.%%e" 目录路径
```

### Q：百度网盘单文件超过 4GB？

7-Zip 分卷：`-v3900m` 每卷 3.9GB，对方下载所有分卷放同目录解压即可。

### Q：客户需要 RAW 文件？

默认只交付 JPG（retouch_cropped）。需要 RAW 则 CR2 一并打包，告知文件体积较大。

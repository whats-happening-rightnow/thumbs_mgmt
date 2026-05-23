# thumbs_mgmt

A suite of three .NET 8 Windows tools for generating, browsing, and deduplicating video thumbnail contact sheets.

## The Workflow

```
thumbz       →    picview      →    imgcomp
(generate)        (browse)          (find dupes)
```

Each video file gets a same-name `.jpg` thumbnail sheet alongside it. All three tools understand this pairing and operate on both files together.

---

## Tools

### thumbz — Thumbnail Sheet Generator

Generates JPG contact sheets (grids of video frames) for every video file in a directory.

**Usage:**
```
thumbz [--skip] <path1> [<path2> ...]
thumbz C:\Videos\MyFolder
thumbz --skip C:\Videos\MyFolder
thumbz C:\Videos\clip.mp4          # single file
```

- Scans the given path(s) for video files
- Skips videos that already have a sheet (idempotent — safe to re-run)
- Cleans up orphaned `.jpg` sheets (no matching video) before processing, unless `--skip` is passed
- For batches of 10+ files, automatically spawns **4 parallel processes** in separate terminal windows to speed things up

**Sheet layout:**
- Horizontal videos: 5 columns × 6 rows (30 frames)
- Vertical videos: 9 columns × 3 rows (27 frames)
- Sheet width: 3500px
- Skips the first and last 2% of the video to avoid intros/credits
- Timestamps drawn in the bottom-right corner of each frame

**Configuration** (`thumbz/appsettings.json`):
```json
{
  "AppSettings": {
    "ThumbnailSheetConfig": {
      "ffmpeg": "C:\\Program Files\\ffmpeg",
      "FinalSheetWidthPx": 3500,
      "BackgroundColorHex": "#E033FF",
      "VideoStartSkipInLengthPercentage": 0.02,
      "SheetFileType": ".jpg",
      "VideoExtensions": [".mp4", ".avi", ".mkv", ".mov", ".wmv", "..."],
      "HorizontalVideo": { "ThumbnailsHorizontal": 5, "ThumbnailsVertical": 6 },
      "VerticalVideo":   { "ThumbnailsHorizontal": 9, "ThumbnailsVertical": 3 }
    }
  }
}
```

**Requirements:** FFMpeg installed and path set in `appsettings.json`.

**Build:**
```
cd thumbz
dotnet build
```

---

### picview — Thumbnail Sheet Viewer

A WPF image viewer designed for browsing thumbnail sheets. Knows about the video/sheet pairing and can act on both files at once.

**Usage:**
```
PicView.exe "C:\Videos\MyFolder\clip.jpg"
```

Or register it as the default `.jpg` viewer (see below) and just double-click any sheet.

**Keyboard Shortcuts:**

| Key | Action |
|-----|--------|
| `→` / `Space` | Next image |
| `←` / `Backspace` | Previous image |
| `Home` / `End` | First / last image |
| `+` / `-` | Zoom in / out |
| `1` | Actual size (100%) |
| `F` / `Escape` | Fit to window |
| `O` | Open file dialog |
| `F2` | Rename (renames sheet + video together) |
| `Delete` | Delete (sends sheet + video to Recycle Bin) |
| `C` | Add sheet + video paths to clipboard (accumulates) |
| `X` | Clear clipboard collection |
| `Enter` | Open the paired video in default player |
| `F5` | Refresh directory |
| `F11` | Toggle fullscreen |

**Mouse:**
- Scroll wheel: zoom (centered on cursor)
- Left click + drag: pan when zoomed in
- Click sort label (top-right): toggle between Name (A-Z) and Date Modified (newest first) — preference is saved

**Registering as default viewer (run as Administrator):**
```
RegisterFileAssociations.bat
```
This adds PicView to the "Open with" list for `.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.webp`, `.tiff`, `.tif`.

**Build:**
```
cd picview
dotnet build
```

**Publish as single `.exe`:**
```
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

---

### imgcomp — Duplicate Image Detector

Compares thumbnail sheets using perceptual hashing to find similar/duplicate videos. Groups similar sheets and prefixes their filenames so they're easy to spot and review in picview.

**Usage:**
```
imgcomp <folder_path>           # detect and mark similar images
imgcomp <folder_path> --clean   # remove all similarity prefixes
```

**How it works:**
1. Computes a perceptual hash for every `.jpg` in the folder
2. Compares all pairs — prints similarity scores
3. Groups files with **>85% similarity** using Union-Find
4. Renames grouped files: `__SAME_001_originalname.jpg` (and renames the paired video too)

**To review duplicates:** After running imgcomp, open the folder in picview. Files in the same group will sort together (they share the same prefix), making it easy to compare and delete.

**To undo:** Run with `--clean` to strip all `__SAME_*` prefixes and restore original filenames.

**Build:**
```
cd imgcomp
dotnet build
```

---

## Typical Workflow

1. **Generate sheets** for a new video folder:
   ```
   thumbz C:\Videos\MyFolder
   ```

2. **Browse sheets** in picview — press `Enter` to preview a video, `Delete` to trash unwanted ones.

3. **Find duplicates** if the folder has grown large:
   ```
   imgcomp C:\Videos\MyFolder
   ```
   Then re-open the folder in picview. Similar groups will sort together — keep one, delete the rest.

4. **Clean up** the similarity prefixes when done:
   ```
   imgcomp C:\Videos\MyFolder --clean
   ```

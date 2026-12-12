# Adding Monument Photos to the Cemetery Viewer

This guide explains how to photograph a monument and get it to display
**identically to every other thumbnail** in the Cemetery Records Viewer.

## The one rule

The viewer shows each thumbnail in a fixed **150 × 100** box — a **3:2
landscape** shape. Supply photos in that shape and they always match.

> **Landscape → crop to 3:2 → save as JPG.**

All the existing monument photos are 3:2 (e.g. 4000 × 2664). A photo with a
different shape (for example an iPhone panoramic at ~2.1:1) will still be
forced into the 150 × 100 box, but the browser will **center-crop** the
overflow in the thumbnail. Cropping to 3:2 yourself is how *you* control what
shows, instead of letting the browser trim the edges.

## Step 1 — Take the photo

- Hold the phone **horizontally (landscape)**.
- Use the normal **Photo** mode — *not* Pano, and *not* the 16:9 setting.
  (The iPhone default 4:3 is fine; you crop to 3:2 next.)
- Frame the monument centered with a little room around it, so cropping
  won't cut anything important.

## Step 2 — Crop to 3:2 (on iPhone)

1. Open **Photos** → tap the photo → **Edit**.
2. Tap the **Crop** icon (bottom right).
3. Tap the **aspect-ratio button** at the top (overlapping rectangles /
   "FREEFORM").
4. Choose **3:2**, making sure it is the **landscape** (wide) orientation —
   toggle it if it appears as 2:3 (tall).
5. Adjust the frame, then tap **Done**.

## Step 3 — Save as JPEG (important)

The viewer only loads `.JPG` / `.jpg` files. iPhones often save as **HEIC**,
which will **not** display. Make sure the final file is JPEG:

- Best: **Settings → Camera → Formats → Most Compatible** *before* shooting,
  so photos save as JPEG directly; **or**
- When exporting / AirDropping, choose **JPEG**; **or**
- Open the photo in **Preview** on the Mac → **File ▸ Export ▸ Format: JPEG**.

## Step 4 — Name the file and place it

- **Name** it using the plot convention, e.g. `UTA26-6VP.JPG`
  (match the style of the other files already in the plot).
- **Place** it in the folder that matches the plot's two-letter prefix:

  | Prefix | Folder                        |
  |--------|-------------------------------|
  | `CY`   | `OICA Church Yard`            |
  | `IT`   | `OICA Intervale Terrace`      |
  | `NY`   | `OICA New Yard`               |
  | `OY`   | `OICA Old Yard`               |
  | `UT`   | `OICA Upper Terrace`          |

## Step 5 — Register it in the data file

Open `data/plots.csv`, find the plot's row, and add the new filename to its
`monument_images` list. Entries are **semicolon-space** separated, in the
order they should appear left-to-right, e.g.:

```
UTA26-5VP.JPG; UTA26-4P.JPG; UTA26-3P.JPG; UTA26-2P.JPG; UTA26-1VP.JPG; UTA26.JPG
```

Save the file and reload the viewer — the new thumbnail will appear at the
same size as all the others, and clicking it opens the full, uncropped image.

## Quick troubleshooting

- **Thumbnail is blank / broken image** — the filename in `plots.csv` doesn't
  exactly match the file on disk (check spelling, and `.JPG` vs `.jpg`), or the
  file is still HEIC. Re-export as JPEG.
- **Thumbnail is cropped more than expected** — the source photo isn't 3:2.
  Re-crop to 3:2 landscape (Step 2). The full image on click is never cropped.
- **Photo shows sideways** — it was shot in portrait; retake or crop in
  landscape 3:2.

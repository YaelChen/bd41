# Piecemaker — Claude Code Project Guide

Piecemaker is a family photo guessing game where photos are hidden behind jigsaw puzzle pieces and revealed step by step. This file tells you everything you need to help the user set up their game.

## Your Role

You help the user:
1. Set up their game (create `game.yaml`, start the server)
2. Add photos and write reveal steps into `game.yaml`
3. Optionally build a collage as the final slide

## Project Structure

- `index.html` — the entire game (single HTML file, no dependencies except js-yaml CDN)
- `game.yaml` — the user's game config (created from `game.template.yaml`)
- `game.template.yaml` — annotated example config
- `photos/` — folder containing the user's photos
- `make_collage.py` — optional script to pre-generate a collage image

## First-Time Setup

If `game.yaml` doesn't exist yet:
1. Copy `game.template.yaml` to `game.yaml`
2. Ask the user for their event title/subtitle and set `page_title` and `game_subtitle`
3. Create the `photos/` directory if it doesn't exist

## Starting the Server

```bash
python3 -m http.server 8080
```

Tell the user to open http://localhost:8080 and use Cmd+Shift+R to hard-refresh if they see stale content.

## How the Grid Works

Every photo is divided into a grid of **640 cells** numbered 1-640, left to right, top to bottom:
- **Landscape** photos (wider than tall): 32 columns x 20 rows
- **Portrait** photos (taller than wide): 20 columns x 32 rows

Cell formula: `cell = (row - 1) * cols + col` (all 1-indexed)

## Adding a New Photo

When the user says they've added a photo:

1. Check the photo exists in `photos/`
2. If it's HEIC, convert it: `sips -s format jpeg photo.heic --out photo.jpg`
3. Determine orientation. Use Python:
   ```python
   from PIL import Image
   w, h = Image.open('photos/filename.jpg').size
   # w > h → landscape (32x20), h > w → portrait (20x32)
   ```
   If PIL can't open it (HEIC), use: `mdls -name kMDItemPixelWidth -name kMDItemPixelHeight photos/filename`
4. Add the photo entry to `game.yaml` with empty `reveal_steps: []`

## Writing Reveal Steps

The user will tag photos using admin mode in the browser, then paste step data like:

```
1: 289 290 291 292 321 322 323 324
2: 238 239 270 271
3: 162 193 194 195
```

When processing these steps:

1. **Deduplicate cells** across steps using first-seen-wins logic. If cell 77 appears in both step 1 and step 2, keep it only in step 1. Report any removed duplicates to the user.

2. **Auto-compute the final step** as all remaining cells not assigned to any earlier step. For a 640-cell grid, collect all cells 1-640 that aren't in any user-provided step.

3. **Write to game.yaml** as structured reveal_steps with `step`, `cells`, and `label: "?"` fields.

Example Python for deduplication and final step:

```python
seen = set()
clean_steps = []
for step_num, cells in user_steps:
    unique = [c for c in cells if c not in seen]
    dupes = [c for c in cells if c in seen]
    seen.update(unique)
    clean_steps.append((step_num, unique))
    if dupes:
        print(f"Step {step_num}: removed duplicate cells {dupes}")

# Final step = all remaining
total = set(range(1, cols * rows + 1))
remaining = sorted(total - seen)
clean_steps.append((len(clean_steps) + 1, remaining))
```

## Collage (Optional Last Slide)

If the user wants a collage as the final slide:

1. The collage is rendered in-browser on a `<canvas>` — it doesn't need a pre-generated image file
2. It uses `is_collage: true` in the yaml entry
3. `collage_source_photos` lists all photo filenames to use as crop sources
4. The grid is the same as a regular photo (20x32 portrait or 32x20 landscape)
5. All 640 cells go in a single reveal step
6. A "Randomize" button in the UI re-renders with fresh random crops

## Important Notes

- **Browser cache**: After editing `game.yaml`, the user must hard-refresh (Cmd+Shift+R) to see changes
- **HEIC files**: Browsers can't display HEIC. Always convert to JPEG first
- **Broken pipe errors** from the Python server are harmless (browser closed connection early)
- **Step 1** is auto-revealed when a photo loads — it should show something recognizable
- **Labels** (`label` field in reveal_steps) are not displayed in the current UI but kept in the data for potential future use
- The `face_cells` field on each photo entry is informational/legacy — the reveal logic uses `reveal_steps` only

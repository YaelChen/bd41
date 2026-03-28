# Piecemaker

A family photo guessing game. Photos are hidden behind jigsaw puzzle pieces and revealed step by step — the audience tries to guess the memory before the full picture is shown.

Built for birthdays, family gatherings, and celebrations. Works on any laptop with a browser.

## How It Works

Each photo is covered by a 640-piece jigsaw grid (32x20 for landscape, 20x32 for portrait). You pre-tag which pieces reveal at each step. During the game, you click **Reveal** to show pieces one step at a time while the audience guesses.

## Quick Start

### 1. Get the code

```bash
git clone <this-repo>
cd piecemaker
```

### 2. Add your photos

Drop your photos into the `photos/` folder. Any format browsers can display works (JPG, PNG, WebP). If you have HEIC files from iPhone, convert them first:

```bash
# macOS:
sips -s format jpeg photo.heic --out photo.jpg
```

### 3. Create your game config

```bash
cp game.template.yaml game.yaml
```

Edit `game.yaml`:
- Set `page_title` — shown in the browser tab
- Set `game_subtitle` — the banner shown above photos during the game
- Add your photos to the `photos` list (see template for the structure)

### 4. Start the server

```bash
python3 -m http.server 8080
```

Open **http://localhost:8080** in your browser.

### 5. Tag your photos — the fun part

This is where you decide what gets revealed at each step. The goal: reveal a small interesting detail first (a face, an object), then gradually show more until the audience guesses.

#### Using the admin mode (visual, recommended):

1. Click **Start**, then click the small gear icon (bottom of screen) to enter admin mode
2. The puzzle grid becomes clickable — click pieces to select them (they highlight in yellow)
3. Set the **Step** number in the admin panel at the bottom
4. Select the pieces you want revealed at that step
5. Copy the text from the text box (it looks like `1: 289 290 291 292`)
6. Click **Clear**, change the step number, and repeat for the next step
7. Share all the step lines with Claude Code — it will write them into `game.yaml` and auto-compute the final "full picture" step

#### Tagging tips:
- **Step 1** is revealed automatically when the photo loads — start with something recognizable (a face, a sign, a distinctive object)
- Use **5-8 steps** per photo for a good pace
- Reveal small clusters of pieces, not scattered individual cells
- Save the most recognizable context for the middle steps
- The last step (full reveal) is auto-computed — you don't need to tag it

### 6. Play!

Once all photos are tagged:
1. Open **http://localhost:8080**
2. Click **Start**
3. Use **Reveal** (or Space/Right arrow) to show pieces step by step
4. Use **Prev/Next** (or PageUp/PageDown) to navigate between photos
5. Use **Undo** (or Left arrow) to hide the last revealed step

## Using with Claude Code

Piecemaker is designed to work great with [Claude Code](https://claude.ai/claude-code). After cloning, just open the project and Claude Code will know what to do — there's a `CLAUDE.md` prompt that teaches it the project.

You can tell Claude Code things like:
- *"I added a new photo vacation.jpg, it's a landscape photo from our trip to Italy 2023"*
- *"Here are the reveal steps for photo 3: 1: 290 291 292 ..."* (paste your admin panel output)
- *"Start the server"*
- *"Add a collage as the last photo"*

Claude Code will handle the yaml, compute final steps, deduplicate cells, and convert HEIC files.

## Grid Reference

Photos are divided into a grid of cells numbered 1-640, left to right, top to bottom:

```
Landscape (32 cols x 20 rows):        Portrait (20 cols x 32 rows):
 1   2   3  ...  32                    1   2   3  ...  20
33  34  35  ...  64                   21  22  23  ...  40
...                                   ...
609 610 611 ... 640                   621 622 623 ... 640
```

Cell number formula: `cell = (row - 1) * cols + col` (1-indexed)

## File Structure

```
piecemaker/
  index.html            # The game (single-file, no build step)
  game.yaml             # Your game config (not committed — personal)
  game.template.yaml    # Template to copy from
  photos/               # Your photos (not committed — personal)
  CLAUDE.md             # Prompt for Claude Code
  .gitignore            # Keeps photos and game.yaml private
```

## Optional: Collage

You can add a fun randomized collage as the last slide. It takes random crops from all your photos and arranges them in a grid. A **Randomize** button lets the audience reshuffle it.

See the commented-out example at the bottom of `game.template.yaml`, or ask Claude Code to *"add a collage as the last photo"*.

## License

MIT

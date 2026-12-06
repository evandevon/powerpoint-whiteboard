# Loop Board: a PowerPoint whiteboard add-in

Loop Board puts up to four whiteboards on a slide. Every stroke is timestamped as you write. When you press **Loop**, that board replays your working stroke by stroke, holds the finished answer for 2.5 seconds, and then starts again. The other boards stay live, so you can work a new problem next to the loop.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole add-in: page, styles and code in one file |
| `manifest.xml` | Tells PowerPoint where the add-in lives |
| `assets/icon-*.png` | Icons |

## 1. Hosting

This repo is served by GitHub Pages at **https://evandevon.github.io/powerpoint-whiteboard/**, and `manifest.xml` already points there. To turn Pages on, go to **Settings → Pages → Deploy from a branch → `main` / root**. Any change pushed to `main` goes live within a minute or two, with no need to reinstall the add-in.

## 2. Load it into PowerPoint (sideloading)

- **PowerPoint on the web:** go to **Home → Add-ins → More Add-ins → My Add-ins → Upload My Add-in** and choose `manifest.xml`. Menu names shift between versions. If you can't find this option, look for "Upload My Add-in" under Insert → Add-ins.
- **Mac:** copy `manifest.xml` into
  `~/Library/Containers/com.microsoft.Powerpoint/Data/Documents/wef/`
  (create the `wef` folder if it's missing). Restart PowerPoint, then go to **Home → Add-ins** and choose it under Developer Add-ins.
- **Windows:** put `manifest.xml` in a shared network folder. Add that folder in **File → Options → Trust Center → Trust Center Settings → Trusted Add-in Catalogs** and tick "Show in Menu". Restart PowerPoint, then go to **Insert → My Add-ins → Shared Folder**.

To roll it out to other staff, a Microsoft 365 admin can deploy the same manifest centrally. Department-managed devices may block sideloading.

## 3. Using it

- Insert it on a slide and resize the frame. Prepare your loops in Normal (edit) view, because that's where they are saved into the file. In Slide Show the boards stay interactive. Drawing there may not be saved, and clicking inside a board takes keyboard focus, so click outside it before you advance the slide.
- Pen colour, size, eraser and paper style are set in the top bar.
- **Ghost** (on by default): while a board loops, the finished working shows faintly underneath, so students can see where the replay is heading.
- On each board:
  - **Loop** replays the board.
  - **Edit** stops the replay so you can keep writing. New strokes are added to the end of the recording.
  - **1×** cycles the playback speed: 1×, 1.5×, 2× or 3×.
  - **Undo** removes the last stroke. Ctrl/Cmd+Z works too.
  - **Clear** wipes the board.
- Pauses between strokes are trimmed to 0.8 seconds, so a loop doesn't sit idle while you think.
- When you use a stylus, touches on the board are ignored, so your palm won't leave marks.
- Boards are saved inside the .pptx (Office document settings), so a prepared loop is there next lesson.

## Tuning

These constants are near the top of the script in `index.html`:

- `GAP`: the longest pause kept between strokes, in ms.
- `HOLD`: how long the finished answer stays on screen before the loop restarts, in ms.
- `COLORS` and `SIZES`: the pen colours and widths.
- `MAXB`: the maximum number of boards.

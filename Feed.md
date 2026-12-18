# Feed

The Feed **watches your ComfyUI output folders**. New pictures and clips show up by themselves as thumbnails, newest first, as soon as ComfyUI makes them. From here you can look at them, read their prompts, and add the good ones to your [Gallery](Gallery).

## Watch a folder

![Watched folders on the Feed page](images/feed-folders.png)

1. Click **Add folder…** (1) and choose your ComfyUI **output** folder. Subfolders are watched too.
2. Add more folders if you like. Click a folder in the list to show only its files, and **Remove** stops watching it.
3. Tick **Images** and **Videos** (2) to choose what's shown.
4. Tick **Hide files already in a gallery** (3) to see only what you haven't added yet.

## Browse your files

![The Feed's thumbnails and size buttons](images/feed-grid.png)

- The newest files are at the top (1). A small badge in the corner shows if it's a **picture** or a **clip**.
- A **green tick** next to the name means the file is already in a gallery.
- Choose the thumbnail size with **Small**, **Medium**, **Large** or **Custom** (2). Custom shows a slider.

## Look closer and add to the Gallery

![The details of a file on the Feed page](images/feed-details.png)

1. Click a file to see it larger on the right, with its **Positive** and **Negative** prompts. **Double-click** a thumbnail or the large picture to open it in the [viewer](#the-viewer).
2. **Open** opens the file in your computer's own program for it; **Show in folder** shows it in its folder.
3. Choose a gallery under **Add to gallery folder** (1) and click **+ Gallery** (2). Select several files (hold **Ctrl** or **Shift**) to add them all at once.
4. Added one by mistake? **− Gallery** (3) takes it out again. Point at it to see which gallery it's in.
5. **Add to note…** puts a copy of the selected files in a note on the [Notes & Ideas](Notes-and-Ideas) page, or starts a new note with them.

## Quick-Clip

**Quick-Clip…** (4) saves the selected clips with one of your [presets](Video#presets), without opening the Video page or changing its settings.

1. Select one or more clips. Pictures are left out: Quick-Clip is for clips.
2. Click **Quick-Clip…** and pick a preset. The clips are saved in the background, where the preset's **Save** tab says. A clip from a Gallery goes in that item's versions folder.
3. The line under the buttons says when they're done, for example "2 clips saved with Logo bottom right".

No presets yet? The menu takes you to the Video page to make one.

## The viewer

**Double-click** a file to see it large, in a window inside Kexvyn. Clips play by themselves, without sound.

![The viewer, with its buttons along the top](images/feed-viewer.png)

- **‹** and **›** (1), the **arrow keys** or the **mouse wheel** show the previous and next file, in the Feed's order.
- **The grip** (2): drag it to ComfyUI, a folder or another program to copy the file there. A picture that fits the window can be dragged by the picture itself too.
- **+ Gallery** and **− Gallery** (3) work just like on the Feed. A green tick means the file is already in a gallery.
- **Edit** (4) opens the tools to [correct a picture](#edit-a-picture).
- **Zoom** with **Ctrl** and the mouse wheel, or **+** and **−**. Drag to move around, and press **0** to fit the window again.
- **F** or a double-click shows it in full screen. **Esc** leaves full screen, then closes the viewer.

> Would you rather use your own program? In [Settings](Settings-and-tips#settings), choose the **Windows program** for a double-click.

## Edit a picture

Click **Edit** in the viewer. It works on pictures, not clips. Nothing is saved until you choose a Save button.

![The Edit panel beside the picture](images/feed-edit.png)

- **Colour** (1): **Brightness**, **Contrast**, **Saturation** and **Warmth**. **Auto fix** stretches the colours so a dull picture gets clear darks and lights.
- **Turn** (2): turn left or right, mirror, or flip upside down.
- **Crop** (3): choose a shape, or **Free**, and click **Crop…**. Drag the box or its corners, then press **Enter**.
- **Touch up** (4): pick a brush and paint on the picture.

| Brush | What it does |
|---|---|
| **Soften** | Blurs a small area, such as rough skin or a harsh edge |
| **Smudge** | Pushes the colours along, like a finger in wet paint |
| **Clone** | **Alt-click** a good area to copy from, then paint over the bad one |
| **Spot heal** | Paint over a spot or blemish. When you let go, it's filled in from the area around it |

**Size** and **Strength** change the brush; the keys **[** and **]** change its size too. **Esc** puts it away.

**Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) go back and forth through every step, and **Reset** brings back the original picture.

### Save it

- **Save** (5) asks where: **Save over the original** replaces your file, and **Save as a new file** keeps it and puts a copy ending in `_edit` beside it. Tick **Don't ask again** to always do the same; you can change that in [Settings](Settings-and-tips#settings).
- **Save as…** lets you choose the folder, the name and the kind of file.
- **Save to Gallery** saves a copy ending in `_edit` beside the original and adds it to your gallery.

A PNG keeps its ComfyUI prompt and workflow when it's saved as a PNG.

> **Tip:** on some Linux desktops, **Alt** with the mouse moves the whole window. If Clone doesn't pick a spot, turn that off in your desktop's window settings.

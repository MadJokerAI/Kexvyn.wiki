# Feed

The Feed **watches your ComfyUI output folders**. New pictures and clips show up by themselves as thumbnails as soon as ComfyUI makes them. From here you can look at them, read their prompts, and add the good ones to your [Gallery](Gallery).

## Watch a folder

![Watched folders on the Feed page](images/feed-folders.png)

1. Click **Add folder…** (1) and choose your ComfyUI **output** folder. Subfolders are watched too.
2. Add more folders if you like. Click a folder in the list to show only its files, and **Remove** stops watching it.
3. Tick **Images** and **Videos** (2) to choose what's shown.
4. Tick **Hide files already in a gallery** (3) to see only what you haven't added yet.

## Browse your files

One notch of the mouse wheel moves one row.

![The Feed's thumbnails and size buttons](images/feed-grid.png)

- The files (1) show their **resolution**, and clips their length. A small badge in the corner shows if it's a **picture** or a **clip**.
- **Sort**, above the files: **Newest** (every time Kexvyn starts), **Oldest**, **Name A-Z**, **Name Z-A**, **Largest file** or **Smallest file**.
- A **green tick** next to the name means the file is already in a gallery.
- Choose the thumbnail size with **Small**, **Medium** or **Large** (2), or any size with the slider.
- **Spacing** sets the space between the thumbnails.
- Untick **Filenames** to hide the names. The pictures then sit closer together; hold the mouse over one to see its name.

## Search

![Searching the Feed](images/feed-search.png)

Click the **search** icon at the top (or press **Ctrl+F**) and type a word from a prompt, a setting or a file name (1). Choose where to look (2):

- **This file** searches the selected file.
- **All files** shows only the files that match, in the folder you have selected.
- **All folders** searches every watched folder.

The first search reads your files, so with many of them it takes a while; a turning circle shows that it's still going. To read each file only once, tick **Remember what has been read** in [Settings](Settings-and-tips#general). It's off at first, so nothing is written to disk until you choose it.

## Look closer and add to the Gallery

![The details of a file on the Feed page](images/feed-details.png)

1. Click a file to see it larger on the right, with its **Positive** and **Negative** prompts. **Double-click** a thumbnail or the large picture to open it in the [viewer](#the-viewer).
2. **Open** opens the file in your computer's own program for it; **Show in folder** shows it in its folder.
3. Choose a gallery under **Add to gallery folder** (1) and click **+ Gallery** (2). Select several files (hold **Ctrl** or **Shift**) to add them all at once.
4. Added one by mistake? **− Gallery** (3) takes it out again. Point at it to see which gallery it's in.
5. **+ Note** puts a copy of the selected files in a note: a new one, or one you already have. See [Notes & Ideas](Notes-and-Ideas).
6. **+ Prompt** saves the prompt stored in the file on the [Prompts](Prompts) page, with a copy of the file.
7. **Generate again…** makes a new version with ComfyUI. It shows when you have turned on [Connect to ComfyUI](ComfyUI).
8. **Delete** moves your own files to the Recycle Bin (Trash on Mac and Linux). **Undo** puts them back. Copies in a gallery or a note are not touched.

The **+** buttons turn green for a moment when the file is saved.

## Share a copy without your prompt

ComfyUI stores your prompt and workflow inside each file, so anyone you send it to can read them. The **Share** button makes a copy without them, and without other hidden data.

Select one or more files, click **Share**, and pick:

- **Save a copy…**: save it where you like.
- **Copy**: put it on the clipboard, to paste with **Ctrl+V** in a chat, an e-mail or a folder.
- **E-mail…**: copies it and opens a new e-mail to paste it into.
- **Your websites**: copies it and opens the site in your browser. Add them in [Settings](Settings-and-tips#settings), under **Sharing**. Kexvyn uploads nothing itself.

Tick **Keep the prompt and workflow** when you do want to send them along; it's off each time Kexvyn starts. The picture or clip itself stays exactly the same, and so does your own file. The button is in the viewer and in the Gallery too.

## Quick-Clip

**Quick-Clip…** (4) saves the selected clips with one of your [presets](Video#presets), without opening the Video page or changing its settings.

1. Select one or more clips. Pictures are left out: Quick-Clip is for clips.
2. Click **Quick-Clip…** and pick a preset. The clips are saved in the background, where the preset's **Save** tab says. A clip from a Gallery goes in that item's versions folder.
3. The line under the buttons says when they're done, for example "2 clips saved with Logo bottom right".

No presets yet? The menu takes you to the Video page to make one.

## The viewer

The viewer isn't a normal picture viewer: it's made for **AI pictures and clips**. You can read the prompt, touch up a picture, keep it, and share it without the prompt, all in one place.

**Double-click** a file to open it. The viewer also opens files from the [Gallery](Gallery), [Notes & Ideas](Notes-and-Ideas) and [Prompts](Prompts).

![The viewer, with its buttons along the top](images/feed-viewer.png)

- The **arrow keys** or the **mouse wheel** show the previous and next file.
- **The grip** (1): drag it to ComfyUI, a folder or another program to copy the file there. A picture that fits the window can be dragged by the picture itself too.
- **+ Gallery**, **− Gallery**, **+ Note** and **+ Prompt** (2) work just like on the Feed. A green tick means the file is already in a gallery.
- **Prompt** (3) shows the file's [prompt and settings](#read-the-prompt).
- **The pencil** (4) opens the tools to [correct a picture](#edit-a-picture).
- **Quick-Clip** saves a clip with one of your presets.
- **Share** (5) makes a [copy without your prompt](#share-a-copy-without-your-prompt).
- **?** (6) lists all the keys.
- The **up arrow** beside it hides the row of buttons. Move the mouse over the viewer and click the **down arrow** to bring it back.
- **Zoom** with **Ctrl** and the mouse wheel, or **+** and **−**. Drag to move around. Press **1** for the picture's real size, and **0** to fit the window again.
- **F** or a double-click shows it in full screen. **Esc** leaves full screen, then closes the viewer.
- **Several viewers** can be open at once, each with its own button on the taskbar: see **When one is already open** in [Settings](Settings-and-tips#viewer). Only the one in front plays sound, unless you choose **All of them** there. Click Kexvyn to bring it in front of them. Closing Kexvyn closes them too.
- **Generate…** makes a new version with ComfyUI, when you have turned on [Connect to ComfyUI](ComfyUI).
- **From File Explorer**, open a picture or clip with Kexvyn (**Open with**) and only the viewer shows, with the other files in that folder.

> Would you rather use your own program? In [Settings](Settings-and-tips#settings), under **Viewer**, choose **The Windows program**.

### Read the prompt

![The Prompt panel beside the picture](images/viewer-prompt.png)

Click **Prompt** (1) or press **P**. The panel (2) shows the **Positive** and **Negative** prompt, each with a copy button. Click **Settings** at the bottom for the model, LoRA, seed and so on.

### Play clips

![A clip in the viewer, with its bar](images/viewer-clip.png)

Clips play by themselves, round and round. Move the mouse over the clip to see its bar (1): pause, jump to another place, turn the sound on or off, and set the volume. A **click** on the clip or **Space** pauses it, and **M** turns the sound on and off.

## Edit a picture

Click the **pencil** in the viewer. It works on pictures, not clips, also those in the Gallery and in your notes. Nothing is saved until you choose a Save button.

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

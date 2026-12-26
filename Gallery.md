# Gallery

The Gallery keeps your best pictures and clips in **categories**, together with the **prompts and settings** that made them. Kexvyn keeps a copy of each file inside the gallery folder, so your gallery stays complete even if you clean up your ComfyUI output folder.

## Gallery folders

![Choosing a gallery folder](images/gallery-folders.png)

1. The first time, pick **Add folder…** in the **Gallery…** dropdown (2) at the top, and choose or make a folder for your gallery.
2. You can keep **several gallery folders**, for example one per project or one per style. Add more and switch between them in the same dropdown.
3. **Add** (1) then puts files in the gallery you have open.

## Add a file

![Adding a clip to the Gallery](images/gallery-add.png)

1. Click **Add** and pick **File…**, or **Folder…** to copy in all the pictures and clips of a folder (not its subfolders; they go in one category). You can also drag a picture or clip onto the Gallery page. You can also add files from the [Metadata page](Metadata) (**Save to gallery**) or the [Feed](Feed).
2. Choose a **Category**, or type a new name. A **Subcategory** is optional.
3. For a clip, Kexvyn shows its **Start**, **Middle** and **End** frames.
4. Click **Save**.

## Categories

![Categories and the file grid](images/gallery-categories.png)

- Click a category on the left (1) to see its files.
- **+ Category** makes a new category, **+ Sub** a subcategory inside the chosen one. **Rename** and **Delete** change the chosen category (2).
- Tick **Images** and **Videos** to choose what's shown. **Edited** and **Merged** show only files with edited versions, or only merged clips.
- **Sort** the items (3), above the files: **Newest** (every time Kexvyn starts), **Oldest**, **Name A-Z**, **Name Z-A**, **Largest file** or **Smallest file**. Newest is the last one saved in this gallery. The number of files is shown beside it.
- Pick the thumbnail size (4): **Small**, **Medium** or **Large**, or any size with the slider. **Spacing** sets the space between them.
- Each thumbnail shows its **resolution**; change or turn off that text in [Settings](Settings-and-tips#appearance).

## See a file and its prompt

![A file in the Gallery with its prompt](images/gallery-details.png)

Click a file to see it on the right, with its **Positive** and **Negative** prompts and its **Settings**. Use the copy icons to copy them.

Give an item a **title**, and write **Comments** about it (a dot shows when there's text). Search finds both.

To add more clips or pictures to an item, click **+ To item**, or drop files on the item's details.

- **View**: open the file in Kexvyn's [viewer](Feed#the-viewer), where you can edit pictures too
- **Rename**: rename the gallery's copy (the file it was added from keeps its name)
- **Source folder**: open the folder the file is in
- **Metadata**: every hidden tag of the file
- **+ Note**: put a copy of the file in a note on the [Notes & Ideas](Notes-and-Ideas) page, or start a new note with it
- **+ Prompt**: save its prompt on the [Prompts](Prompts) page, with a copy of the file
- **Generate again…**: make a new version with ComfyUI. It shows when you have turned on [Connect to ComfyUI](ComfyUI)
- **Share**: a [copy without the prompt](Feed#share-a-copy-without-your-prompt) and other hidden data
- **Delete**: moves the file to your Recycle Bin (on a network or removable drive, to a Trash folder inside the gallery folder). Changed your mind? Click **Undo**.

> **Tip:** drag a file out of the Gallery onto another app. Drop a ComfyUI picture onto ComfyUI to open the workflow that made it.

## Edit, versions and export

![Edit in Image, Export and the Edited filter](images/gallery-edit.png)

**Edit** (1) sends the file to that page, so you can add a logo, text, colours and so on. When you save, Kexvyn asks where the edited file should go:

- **In the gallery item**: it's kept with the original, in a versions folder inside the item. You see it under **Versions**, below the buttons. Click a version to use the buttons on it (View, Export, Edit and so on), and to see its own prompt and settings.
- **Choose a folder…**: it's saved somewhere else, and the gallery stays as it was.

Tick **Edited** (3) to see only the files that have edited versions.

**Export** (2) saves a copy of the file somewhere else, for example to share it:

![The Export window](images/gallery-export.png)

1. **Name**: what to call the copy. Leave it as it is to keep the file's own name.
2. Choose what to export:
   - **Only the file**: just the picture or clip
   - **All files, in a folder**: the file and its thumbnails, in a new folder
   - **As a zip**: the same, packed in one zip file to share
3. **Include versions** also takes the edited versions along (with All files and As a zip).
4. Click **Export…** and choose where to save it.

## Merged clips

![A merged clip in the Gallery, with what it was made from](images/gallery-merged.png)

When you merge clips on [Merge / Edit](Merge-Clips) and choose **Add to the Gallery**, the merged video becomes a gallery item of its own.

- Its thumbnail has a **merge mark** in the top right corner (1). You can change the mark's colours in [Settings](Settings-and-tips).
- **Made from** (2) lists the clips it was made of. Click an item number to jump to that item.
- Tick **Merged** (3) to see only merged clips.

## Models and LoRAs

![The models and LoRAs your files were made with](images/gallery-models.png)

Click **Models** (1) to see which models and LoRAs your files were made with. The lists take the place of the categories on the left, and each name shows how many files used it.

- **Click a model or a LoRA** (2) to see only the files made with it. Pick one model and one LoRA to see the files that used both. Click a picked name again to turn it off.
- Type in **Search models and LoRAs** (3) to find a name quickly in long lists.
- **Show all** shows every file again. Click **Models** once more to go back to the categories.

Kexvyn reads the names from the ComfyUI settings saved in each file, so files without them don't show up in the lists.

## Search

![Searching the Gallery](images/gallery-search.png)

Click the **search** icon at the top (or press **Ctrl+F**) and type a word, for example a character or a style from your prompts.

- **All files** searches every category and shows only the files that match.
- **This file** searches the prompt of the selected file.
- **All galleries** searches every gallery folder on the list, not only the one shown.

> **Tip:** don't need the ComfyUI settings in the Gallery? Turn them off in [Settings](Settings-and-tips) under **Appearance**.

## Updates and lost files

Updates never change or remove your Gallery folders, and you can go back to an older version and keep using them.

If something gets lost anyway, nothing is gone for good:

- **The list was deleted:** the Gallery puts it back by itself the next time it opens, with your categories, prompts and edited versions. The bottom-left corner says how many items were put back.
- **The list is damaged:** the Gallery says so. Open the folder list at the top and pick **Rebuild "folder name"…**. Kexvyn looks through the item folders and puts every clip and picture back. Nothing is deleted: the old list is kept as `gallery.json.before-rebuild`.
- **A folder you put back by hand** (for example from the Recycle Bin) shows up again by itself.
- **An item's own info file is missing or damaged:** the item still shows its prompts, read from the clip or picture itself, with a warning under its name. Click **Rebuild now** in the warning to write a new info file. The damaged one is kept as `info-damaged.json`.

Each change also keeps a spare copy of the list, `gallery.json.bak`. Leave it in the folder: it's what lets Kexvyn bring everything back.

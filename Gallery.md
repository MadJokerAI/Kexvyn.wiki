# Gallery

The Gallery keeps your best pictures and clips in **categories**, together with the **prompts and settings** that made them. Kexvyn keeps a copy of each file inside the gallery folder, so your gallery stays complete even if you clean up your ComfyUI output folder.

## Gallery folders

![Choosing a gallery folder](images/gallery-folders.png)

1. The first time, click **Add folder…** (1) and choose or make a folder for your gallery.
2. You can keep **several gallery folders**, for example one per project or one per style. Switch between them with the **Gallery folder** dropdown (2).

## Add a file

![Adding a clip to the Gallery](images/gallery-add.png)

1. Click **+ Add file**, or drag a picture or clip onto the Gallery page. You can also add files from the [Metadata page](Metadata) (**Save to gallery**) or the [Feed](Feed).
2. Choose a **Category**, or type a new name. A **Subcategory** is optional.
3. For a clip, Kexvyn shows its **Start**, **Middle** and **End** frames.
4. Click **Save**.

## Categories

![Categories and the file grid](images/gallery-categories.png)

- Click a category on the left (1) to see its files.
- **+ Category** makes a new category, **+ Sub** a subcategory inside the chosen one. **Rename** and **Delete** change the chosen category (2).
- Tick **Images** and **Videos** to choose what's shown.
- Drag the **Size** slider (3) to make the thumbnails bigger or smaller.

## See a file and its prompt

![A file in the Gallery with its prompt](images/gallery-details.png)

Click a file to see it on the right, with its **Positive** and **Negative** prompts and its **Settings**. Use the copy icons to copy them.

- **Open**: open the file in your usual player or viewer
- **Rename file**: rename the gallery's copy (the file it was added from keeps its name)
- **Source folder**: open the folder the file is in
- **Metadata**: every hidden tag of the file
- **Remove**: moves the file to a Recycle Bin folder inside the gallery folder. Changed your mind? Click **Undo**.

## Models and LoRAs

![The models and LoRAs your files were made with](images/gallery-models.png)

Click **Models** (1) to see which models and LoRAs your files were made with. The lists take the place of the categories on the left, and each name shows how many files used it.

- **Click a model or a LoRA** (2) to see only the files made with it. Pick one model and one LoRA to see the files that used both. Click a picked name again to turn it off.
- Type in **Search models and LoRAs** (3) to find a name quickly in long lists.
- **Show all** shows every file again. Click **Models** once more to go back to the categories.

Kexvyn reads the names from the ComfyUI settings saved in each file, so files without them don't show up in the lists.

## Search

![Searching the Gallery](images/gallery-search.png)

Click **Search** (or press **Ctrl+F**) and type a word, for example a character or a style from your prompts.

- **All files** searches every category and shows only the files that match.
- **This file** searches the prompt of the selected file.
- **All folders** searches every gallery folder on the list, not only the one shown.

> **Tip:** don't need the ComfyUI settings in the Gallery? Turn them off in [Settings](Settings-and-tips) under **Gallery page**.

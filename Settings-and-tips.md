# Settings and tips

## Settings

Click **Settings** at the top right. The list on the left has five sections.

### General

![The General section](images/settings-general.png)

- **Start page**: the page Kexvyn opens with, or the one you used last.
- **When a job is done**: do nothing, play a sound, or open the folder with the saved file.
- **Metadata tab at start**: as you left it, or always **Keep** or **Remove all**.
- **Updates** (Windows): **Check for updates**, or tick **Check when Kexvyn starts**. When there's a new version, Kexvyn offers to **Download and install** it. On Mac and Linux, download the new file from the [Releases page](https://github.com/MadJokerAI/Kexvyn/releases).

### Appearance

![The Appearance section](images/settings-appearance.png)

- **Theme**: **Dark**, **Light**, or **Same as system**, which follows the choice in your computer's settings.
- **Order of the pages**: select a page and click **Move up** or **Move down** to change the order of the buttons at the top.
- **Show ComfyUI settings**: untick a page to show only the prompts there.
- **Badge on merged clips**: the colours of the merge mark in the Gallery. **Default** brings back the blue.

### Viewer

![The Viewer section](images/settings-viewer.png)

- **Double-click opens**: **Kexvyn's [viewer](Feed#the-viewer)**, or **The Windows program** for the file.
- **Size of the viewer** and **Place on the screen**: how large it opens, and where.
- **Sound** and **Volume at start**: whether clips play with sound, and how loud.

### Saving & deleting

![The Saving and deleting section](images/settings-saving-deleting.png)

- **Saving edited pictures**: whether the viewer's **Save** asks where to save. **When it doesn't ask**, it saves as a new file or over the original.
- **Deleting files**: tick **Ask before deleting a file** to be asked each time. Deleted files go to the Recycle Bin, and **Undo** puts them back.

### Folders

![The Folders section](images/settings-folders.png)

- Where your **Gallery**, **Notes & Ideas**, **Projects** and **Prompts** are kept. Changing a folder moves nothing: what you have stays in the old folder, and shows again if you choose it again.
- **Merged clips go to**: the first clip's folder, a folder you choose, or the Gallery.

## About

**About** shows your version, a link to this project, and **Open license files** for FFmpeg, ExifTool and RIFE, which Kexvyn uses.

## Tips

- **Drag and drop** works everywhere: videos, pictures and logos can be dropped straight onto the window. Hold a dragged file over a page button at the top, and that page opens, so you can drop it there.
- **Your originals are safe.** Kexvyn saves a new file with an ending such as `_logo`, and leaves the file you started with alone. The one exception is editing a picture in the viewer: there you can choose to save over the original, and Kexvyn asks first unless you've turned that off.
- **Many files at once.** Everything you set up is used for every ticked file, so you can finish a whole batch with one click.
- **Before posting online**, use [Share copy…](Feed#share-a-copy-without-your-prompt), or **Remove all** on the Metadata tab, if you don't want others to read your prompt.

## Something went wrong?

| Problem | What to try |
|---|---|
| Windows says "Windows protected your PC" | Click **More info**, then **Run anyway**. The installer isn't signed, which is why Windows warns. |
| macOS says it can't check the app | Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**. |
| Smooth motion is slow | RIFE runs on your graphics card. Without one, Kexvyn uses FFmpeg, which is slower. Under **Graphics card**, try another card if you have more than one. |
| Seamless cut doesn't work | It needs RIFE and a graphics card that can run it. |
| No prompt is shown | The file may not come from ComfyUI, or its metadata was removed when it was saved or shared. |

Still stuck? Please tell me in [Issues](https://github.com/MadJokerAI/Kexvyn/issues). Say what you did, what happened, and which version you have (see **About**).

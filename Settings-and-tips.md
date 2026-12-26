# Settings and tips

## Settings

Click the **gear** at the top right. The list on the left has seven sections.

### General

![The General section](images/settings-general.png)

- **Start page**: the page Kexvyn opens with, or the one you used last.
- **When a job is done**: do nothing, play a sound, or open the folder with the saved file.
- **Go back to the Gallery after editing one of its files**: opens the Gallery with the item selected when it's saved. **Show in Gallery** beside Start does it by hand.
- **Metadata tab at start**: as you left it, or always **Keep** or **Remove all**.
- **Updates** (Windows): **Check for updates**, or tick **Check when Kexvyn starts**. When there's a new version, Kexvyn offers to **Download and install** it. On Mac and Linux, download the new file from the [Releases page](https://github.com/MadJokerAI/Kexvyn/releases).
- **Feed search**: tick **Remember what has been read** to keep what the [Feed's search](Feed#search) has read in a file on your computer, so it isn't read again. Unticking it deletes that file.

### Appearance

![The Appearance section](images/settings-appearance.png)

- **Theme**: **Dark**, **Light**, or **Same as system**, which follows the choice in your computer's settings.
- **Order of the pages**: select a page and click **Move up** or **Move down** to change the order of the buttons at the top.
- **Show ComfyUI settings**: untick a page to show only the prompts there.
- **Badge on merged clips** and **on edited files**: the colours and size of the marks in the Gallery. **Default** brings back the blue.
- **Frame on thumbnails**: the colour and width of the thin frame around them.
- **Text on thumbnails**: the resolution (and in the Feed a clip's length) at the bottom of each one. Show or hide it, and choose its colour and size.

### Viewer

![The Viewer section](images/settings-viewer.png)

- **Double-click opens**: **Kexvyn's [viewer](Feed#the-viewer)**, or **The Windows program** for the file.
- **Size of the viewer** and **Place on the screen**: how large it opens, and where.
- **When one is already open**: use the same window, open another, or ask each time.
- **Sound** and **Volume at start**: whether clips play with sound, and how loud.
- **Sound with several open**: **Only the one in front** plays sound, or **All of them**.
- **At the first and last file**: a short sound when you reach the end of the list.

### Saving & deleting

![The Saving and deleting section](images/settings-saving-deleting.png)

- **Saving edited pictures**: whether the viewer's **Save** asks where to save. **When it doesn't ask**, it saves as a new file or over the original.
- **Deleting files**: tick **Ask before deleting a file** to be asked each time. Deleted files go to the Recycle Bin, and **Undo** puts them back.
- **Messages with Undo stay**: how long the message and its button are shown, from 5 to 60 seconds.

### Sharing

![The Sharing section](images/settings-sharing.png)

Your own **websites** for the [Share menu](Feed#share-a-copy-without-your-prompt): **Add…**, **Change…**, **Remove**, and move them up or down.

### Folders

![The Folders section](images/settings-folders.png)

- Where your **Gallery**, **Notes & Ideas**, **Projects**, **Prompts** and **Audio** are kept. Changing a folder moves nothing: what you have stays in the old folder, and shows again if you choose it again.
- **Merged clips go to**: the first clip's folder, a folder you choose, or the Gallery.

### ComfyUI

![The ComfyUI section](images/settings-comfyui.png)

- **Connect to ComfyUI (experimental)**: adds the buttons that send work back to ComfyUI. It's off until you tick it, and while it's off, Kexvyn never contacts ComfyUI. See [ComfyUI](ComfyUI).
- **Your ComfyUI addresses**: **Add…**, **Change…**, **Remove**, and drag them into order. **Test** asks the selected one whether it's online.

## About

**About** shows your version, a link to this project, and **Open license files** for FFmpeg, ExifTool and RIFE, which Kexvyn uses.

## Tips

- **Search** any page with the icon at the top, or **Ctrl+F**. What you search for is highlighted.
- **Only one Kexvyn** runs at a time: starting it again brings the window to the front.

- **Drag and drop** works everywhere: videos, pictures and logos can be dropped straight onto the window. Hold a dragged file over a page button at the top, and that page opens, so you can drop it there.
- **Your originals are safe.** Kexvyn saves a new file with an ending such as `_logo`, and leaves the file you started with alone. The one exception is editing a picture in the viewer: there you can choose to save over the original, and Kexvyn asks first unless you've turned that off.
- **Many files at once.** Everything you set up is used for every ticked file, so you can finish a whole batch with one click.
- **Before posting online**, use [Share](Feed#share-a-copy-without-your-prompt), or **Remove all** on the Metadata tab, if you don't want others to read your prompt.

## Something went wrong?

| Problem | What to try |
|---|---|
| Windows says "Windows protected your PC" | Click **More info**, then **Run anyway**. The installer isn't signed, which is why Windows warns. |
| macOS says it can't check the app | Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**. |
| Smooth motion is slow | RIFE runs on your graphics card. Without one, Kexvyn uses FFmpeg, which is slower. Under **Graphics card**, try another card if you have more than one. |
| Seamless cut doesn't work | It needs RIFE and a graphics card that can run it. |
| ComfyUI is shown as offline | Check that it's running, and click **Test** in Settings, under ComfyUI. On another computer it must be started with `--listen`, and that computer's firewall must let it through. |
| No prompt is shown | The file may not come from ComfyUI, or its metadata was removed when it was saved or shared. |

Still stuck? Please tell me in [Issues](https://github.com/MadJokerAI/Kexvyn/issues). Say what you did, what happened, and which version you have (see **About**).

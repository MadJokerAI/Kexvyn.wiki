# Settings and tips

## Settings

Click **Settings** at the top right.

![The Settings window](images/settings.png)

- **Appearance**: **Dark**, **Light**, or **Same as system**, which follows the choice in your computer's settings.
- **Metadata page** and **Gallery page**: untick **Show the ComfyUI settings** to show only the prompts.
- **Merged clip badge**: the colours of the merge mark on merged clips in the Gallery. **Ring colour…** sets the ring, which fades to dark like the Kexvyn logo, and **Symbol colour…** the merge symbol. **Default** brings back the blue.
- **Feed page**: what a **double-click** on a file opens: **Kexvyn's [viewer](Feed#the-viewer)** or the **Windows program** for it. **Ask where to save an edited picture** decides if the viewer's **Save** asks first. When it doesn't ask, choose **As a new file** or **Over the original**.
- **Updates** (Windows): **Check for updates**, or tick **Check for updates when Kexvyn starts**. When there's a new version, Kexvyn offers to **Download and install** it. On Mac and Linux, download the new file from the [Releases page](https://github.com/MadJokerAI/Kexvyn/releases).

## About

**About** shows your version, a link to this project, and **Open license files** for FFmpeg, ExifTool and RIFE, which Kexvyn uses.

## Tips

- **Drag and drop** works everywhere: videos, pictures and logos can be dropped straight onto the window. Hold a dragged file over a page button at the top, and that page opens, so you can drop it there.
- **Your originals are safe.** Kexvyn saves a new file with an ending such as `_logo`, and leaves the file you started with alone. The one exception is **Edit** in the Feed's viewer: there you can choose to save over the original, and Kexvyn asks first unless you've turned that off.
- **Many files at once.** Everything you set up is used for every ticked file, so you can finish a whole batch with one click.
- **Before posting online**, use **Remove all** on the Metadata tab if you don't want others to read your prompt.

## Something went wrong?

| Problem | What to try |
|---|---|
| Windows says "Windows protected your PC" | Click **More info**, then **Run anyway**. The installer isn't signed, which is why Windows warns. |
| macOS says it can't check the app | Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**. |
| Smooth motion is slow | RIFE runs on your graphics card. Without one, Kexvyn uses FFmpeg, which is slower. Under **Graphics card**, try another card if you have more than one. |
| Seamless cut doesn't work | It needs RIFE and a graphics card that can run it. |
| No prompt is shown | The file may not come from ComfyUI, or its metadata was removed when it was saved or shared. |

Still stuck? Please tell me in [Issues](https://github.com/MadJokerAI/Kexvyn/issues). Say what you did, what happened, and which version you have (see **About**).

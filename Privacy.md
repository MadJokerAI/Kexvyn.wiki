# Privacy

Kexvyn works on your own computer. Your pictures, clips, prompts and settings stay there.

## What stays on your computer

- **Everything you do in Kexvyn.** Adding a logo, merging clips, reading prompts, the Gallery and the Feed all happen on your computer, with FFmpeg, ExifTool and RIFE, which come with Kexvyn.
- **No account, no tracking, no usage statistics.** Kexvyn never sends your files, prompts or settings anywhere, unless you turn on [Connect to ComfyUI](#your-own-comfyui).

## The only time Kexvyn goes on the internet by itself: updates

Kexvyn checks for a new version only when you click **Check for updates** in [Settings](Settings-and-tips), or each time it starts if you turn that on there. It's off until you choose it.

- The check asks GitHub, where Kexvyn is published, which version is the newest. Nothing about you or your files is sent. GitHub sees the request the same way it sees any visit to its website.
- **Windows:** when you choose **Download and install**, Kexvyn downloads the installer from GitHub and checks it against its checksum. If they don't match, the download is deleted and never run.
- **Mac and Linux:** Kexvyn opens the download page in your browser instead.

Links, such as the source code in **About**, open in your own browser.

## Your own ComfyUI

**Connect to ComfyUI** in [Settings](Settings-and-tips#comfyui) is off until you turn it on. While it's off, Kexvyn never contacts ComfyUI. While it's on:

- Kexvyn asks the ComfyUI you chose whether it's online, every 10 seconds, while the Prompts page or a Generate window is shown.
- When you click **Generate**, it sends the workflow with your prompts and the seed to that address, and follows the job until it's done. Your picture or clip isn't sent.
- It only goes to the address you chose: this computer, unless you add another one. The connection to another computer isn't encrypted, unless its address starts with `https://`, so use one on your own network.

What ComfyUI does with a workflow is up to ComfyUI and the nodes you have installed there.

## Sharing

**E-mail…** and your own websites in the **Share** menu only copy a clean file to the clipboard and open your e-mail program or browser. You decide what you paste and send; Kexvyn uploads nothing.

## Where your data is kept

- **Settings:** in the file `.kexvyn-qt.json` in your home folder.
- **Gallery:** in the gallery folders you choose, with a copy of each file and its prompt. Removed items go to your Recycle Bin, or to a Trash folder inside the gallery folder on network and removable drives.
- **Notes, projects, prompts and audio:** in the folders you choose for them, under **Folders** in [Settings](Settings-and-tips).
- **Finished files:** next to the originals, or in the folder you choose on the Save tab.

## Your prompts travel with your files

ComfyUI saves your prompt and settings **inside** each picture and clip, and anyone who gets the file can read them, for example with the [Metadata page](Metadata). To share a file without them, use [Share](Feed#share-a-copy-without-your-prompt), or choose **Remove all** on the Metadata tab before you save it. See [Video: Metadata](Video#metadata).

# Merge / Edit

**Merge / Edit** puts your clips on a timeline, where you can cut and arrange them, and joins them into one video with a transition at every cut. It's perfect for turning a set of AI clips into one longer video.

It's part of the [Video page](Video): click **Merge / Edit** above the list. **Single / Batch**, next to it, saves every video as its own file instead. Both use the same list and the same settings.

## Put clips on the timeline

![Merge / Edit with the clips on the timeline](images/merge-timeline.png)

1. On the Video page, click **Merge / Edit** (1).
2. Click **+ Add clips**, or drag clips onto the window. They're numbered in the list in the order they're joined.
3. The clips appear as blocks on the **timeline** (2). **Drag a block**, or a row in the list, to change the order. Untick a clip to leave it out.
4. Between two clips you see how they meet, for example **Fade** and **1.0 s**. Click it to choose another transition, and how long it lasts.
5. Set the **Name of the merged video** on the **Save** tab (3).

> **Tip:** need more room? Drag the small bar above the timeline up to make it taller.

## Play, split, trim and undo

![The buttons above the timeline](images/merge-controls.png)

- **▶** (1) plays the selected clip. The **handle** (the line over the clips) shows where you are: drag it along all the clips, or move it with the **arrow keys** (**Shift**: one second at a time). Click it to play from there.
- **Play all** (2) plays the ticked clips one after another, right away. The transitions show as plain cuts.
- **Preview with transitions** (3) shows the merged video as it will be, with transitions, logo, text, colours and sound. See [below](#preview-with-transitions).
- **Split** (4) turns the handle into **scissors**. Put them where you want to cut and click: the clip becomes two pieces, each with its own row in the list. Click **Split** again to get the play handle back.
- **Trim** a clip by dragging the left or right side of its block. The row in the list shows the part that's used, for example `from 1.0 s`.
- **Undo** (5), or **Ctrl+Z**, takes back the last split, trim, paste or delete.
- **Crossfade sound** (6): the sound fades along with each transition. When it's off, the sound cuts straight over in the middle of each one.

## Change the sound along a clip

![The sound lines on the timeline](images/merge-sound.png)

1. Click **Sound** (1). Every clip on the timeline (2) shows a line: how loud it is from start to end.
2. **Click the line** to make a point, and **drag a point** up for louder or down for quieter. Between two points the sound glides from one to the other.
3. Click **Sound** again when you're done, to move and trim clips as before.

Or **right-click** a clip: **Fade in** and **Fade out** start or end it softly, **Set volume…** sets the whole clip, and **Reset sound** brings back the original. **Undo** takes back a change.

## Your own audio

![Audio on the timeline](images/merge-audio.png)

Music, voices and other sounds go in a row of their own under the clips.

1. Click **+ Audio** (1), or drop an audio file on the row. It's placed where the handle is. You can also use **Use as music** on the [Audio](Audio) page.
2. Each file is a **block** (2) with its name and shape:
   - **Drag** it to move it, and drag a side to trim it.
   - **Split**, **Delete**, **Ctrl+C**, **Ctrl+V** and **Undo** work as for clips.
   - With **Sound** on, it has a volume line like the clips. **Fade in**, **Fade out** and **Set volume…** are in its right-click menu.

The audio stays at its time in the finished video when you move or trim clips. What goes past the end isn't heard.

**One clip is enough:** you can use the timeline to cut and edit the sound of a single video.

## Preview with transitions

![The preview, in the middle of a fade](images/merge-preview.png)

1. Tick at least two clips, and click the button with the **two circles**.
2. Kexvyn makes a small, quick version of the merged video in the background. Long clips take a while. Close the window to cancel.
3. It plays by itself. **Space** stops and plays, the slider jumps to another place, and **F** or a double-click shows it in full screen.

If nothing has changed, the next click plays it again at once. The preview is smaller than the real video and has no smooth motion; the video you save gets full size and quality.

## Copy, paste and delete

Select a clip or piece on the timeline, then:

- **Ctrl+C** copies it, and **Ctrl+V** puts a copy right after the selected clip.
- **Delete** removes it. **Undo** brings it back.

Right-click a clip for the same: **Copy**, **Paste after** and **Delete**, plus **Show in folder** and **Leave out of the merge**.

## Save it as a project

![Open project and Save project](images/merge-project.png)

**Save project…** (2) keeps all your work on the timeline, and **Open project…** (1) brings it back another day. Beside the project's name you see **own copies** or **linked files**. See [Projects](Projects).

## Clips of another size

The merged video gets the size of the **first** clip. If a clip has another size, Kexvyn tells you under the list and puts an **orange mark** on its row. Click the mark to choose how that clip fits:

- **Fit, blurred background** (the default): the whole clip, with a blurred copy of itself around it
- **Fit, black bars**: the whole clip, with black bars around it
- **Fill, cut off the edges**: fills the picture, cutting off what doesn't fit

## Transitions

| Transition | What it does |
|---|---|
| **Cut** | One clip straight after the other |
| **Fade** | The next clip fades in over the last one |
| **Fade to black** / **Fade to white** | Fades out to black or white, then in again |
| **Slide** | The next clip slides in and pushes the last one out |
| **Wipe** | The next clip is wiped in across the picture |
| **Seamless cut** | Hides a jump where a piece of the same shot was cut out |
| **And more** | Dissolve, Circle, Radial, Zoom in, Pixelize, Blur, Squeeze, Diagonal, and others |

> **Seamless cut** makes a few new frames on each side of the cut with RIFE, so the jump disappears. It works best when both clips are from the same shot, for example when you split a clip and cut a pause out of it.

## Save the merged video

1. Click **Merge** (where **Start** usually is).
2. Kexvyn asks for a **File name** and where to save:
   - **Add to the Gallery**: the merged video becomes a new item in your [Gallery](Gallery). This is picked for you when any of the clips came from the Gallery. With several gallery folders, choose one in the dropdown.
   - **Choose a folder…**: saved in a folder you pick. Tick **Also add to the Gallery** to put a copy in the Gallery too.
   - **Same folder as the first clip**: saved next to the first clip. It isn't offered when a clip came from the Gallery, so nothing is ever saved inside a gallery item.
3. Click **Merge** again. With the Gallery, Kexvyn then asks for a category, just like when you [add a file](Gallery#add-a-file).

In the Gallery, a merged video has a **merge mark** in its top right corner and shows the clips it was **made from**. See [Merged clips](Gallery#merged-clips).

![Where to save the merged video](images/merge-save.png)

The Logo, Text, Audio, Color, Metadata and Quality & Motion tabs work here too, just like with [Single / Batch](Video). Your own audio goes on the timeline, as [above](#your-own-audio).

# Video

The Video page is where you finish your clips: add a logo or text, change the sound and colours, clean the metadata, and save. Everything you set up is used for **every ticked video** in the list, so you can finish many videos in one go.

The switch above the list chooses how they're saved: **Single / Batch** saves every video as a finished file of its own (this page), and **[Merge / Edit](Merge-Clips)** edits them on a timeline and joins them into one video.

**On this page:** [Add videos](#add-videos) · [Logo](#logo) · [Text](#text) · [Audio](#audio) · [Color](#color) · [Metadata](#metadata) · [Quality & Motion](#quality--motion) · [Save](#save) · [Preview and Start](#preview-and-start)

## Add videos

![The file list on the Video page](images/video-files.png)

1. Click **+ Add video**, or drag videos onto the window.
2. Tick the videos you want to save. Untick one to skip it.
3. Click a video to see it in the preview.
4. **Clear** empties the list. To see every hidden tag of a video, right-click it and pick **Metadata**.
5. **Single / Batch** or **Merge / Edit**: save each video on its own, or [merge them into one](Merge-Clips).

The **Preset** dropdown (3) is explained under [Presets](#presets) below.

## Presets

A preset keeps the Video page's settings under a name: logo, text, colour, sound, size and where to save. Use one when you often save clips the same way, for example one for each place you share them.

- **Make one:** set everything up, open the **Preset** dropdown beside **+ Add video** and pick **Save current settings as new preset…**. Give it a name.
- **Use one:** pick its name in the dropdown. The page is set from it, logo included.
- **Change one:** pick it, change the settings, then pick **Update "name" with the current settings**. **Rename** and **Delete** are in the same list.
- Presets work in **Single / Batch** and **Merge / Edit**. On the [Feed](Feed) page, **Quick-Clip** saves clips with a preset in one click. Tick **Quick-Clip adds "name" clips to the Gallery** to have those clips offered to the [Gallery](Gallery) afterwards.

## Logo

![The Logo tab](images/video-logo.png)

1. Tick **Add logo to videos**.
2. Pick a **slot** (1–5) and click **Load** to choose your logo picture. Each slot keeps its own logo, so you can switch between, for example, a light and a dark logo. **Delete** empties the slot, and **Undo** brings it back.
3. Set how it looks:
   - **Size**: how big the logo is
   - **Distance from edge**: the space between the logo and the edge of the video
   - **Opacity**: how see-through it is
4. Choose the **Position** with the 3×3 grid, or drag the logo in the preview.
5. Choose a **Movement** from the dropdown:
   - **Still**: stays where you place it
   - **Slide**: moves from **Start** to **End** across the video
   - **Slide 2**: slides from Start to End and fades out, then another fades in at **Appear** and slides to **Finish**
   - **Drift**: slowly circles the place you chose; a dashed box in the preview shows how far it goes
   - **Bounce**: bounces inside a dashed box; drag the box or its corners in the preview
6. **Rotation**, under Movement, turns the logo; **Reset** puts it straight again.

> **Tip:** with Slide and Slide 2, click **Start**, **End**, **Appear** or **Finish** first, then pick a place on the grid for it.

## Text

![The Text tab](images/video-text.png)

1. Tick **Add a text box** and type your text.
2. Choose the **font**, then set:
   - **Text size** and **Box size**
   - **Space inside the box**: room between the text and the edge of its box
   - **Distance from edge**: room between the box and the edge of the video
3. Click the colour squares to choose the colour of the **Text** and the **Box**. The slider next to each sets how see-through it is. Set the box to 0% to show only the text.
4. **Position**, **Movement** and **Rotation** work just like on the [Logo tab](#logo).
5. **Shape** gives the text a shape. Pick one in the small dropdown, then drag the slider; in the middle the text is straight:
   - **Bend**: right arches the text up, left curves it down like a smile
   - **Wave**: the text rides waves; the further from the middle, the higher they are. Right starts them going up, left going down
   - **3D**: the letters stand out with depth, in a darker shade of the text colour. Right puts the depth toward the bottom right, left toward the bottom left

   The box follows the shape, and the saved video looks just like the preview.
6. **Effect** chooses how the text comes in when the video starts. **Length** sets how many seconds it takes:
   - **Fade in**: the text appears little by little
   - **Fade in and out**: it also fades away at the end
   - **Slide in**: it comes in from the nearest edge

   Effects work together with **Movement**. Click **▶** to see one in the preview.

## Audio

![The Audio tab](images/video-audio.png)

**The clip's own sound**
- Drag **Volume**, or click **Mute**, **50%**, **100%**, **150%** or **200%**. Above 100%, a limiter keeps loud parts clean. You can change it while the preview plays.
- Tick **Remove the clip's own sound completely** to save the video without its sound track.

**Add music or a voice**
1. Click **Add audio…** and choose a sound file.
2. **Volume of the added audio**: how loud it is next to the clip's own sound.
3. **Starts at**: when in the video it begins.
4. **Plays for**: how long it plays.
5. Untick **On** to leave the added audio out of the preview and the saved video for now, without removing it. Tick it again to bring it back.
6. **Remove** takes the added audio away again.

The added audio here is one file for all the videos. Sounds you keep on the [Audio](Audio) page can be put here with **Use as music**. With Merge / Edit you place your audio [on the timeline](Merge-Clips#your-own-audio) instead.

## Color

![The Color tab](images/video-color.png)

1. Tick **Adjust colors**.
2. Drag **Brightness**, **Contrast**, **Saturation** and **Warmth** until it looks right in the preview.
3. **Reset** puts them all back.

The logo and the text keep their own colours; only the video changes.

## Metadata

Metadata is hidden information inside a file: title, author, dates, camera details, the place it was made, and the **AI prompts** ComfyUI saves. Choose what happens to it:

![The Metadata tab](images/video-metadata.png)

- **Keep**: everything stays as it is. The box shows what the selected video has.
- **Remove all**: everything is removed, including location, dates, software details and AI prompts. Good before sharing online, if you don't want to show your prompt.
- **Replace**: everything is removed first, then your own **Title**, **Author**, **Comment**, **Copyright**, **Description** and **Creation date** are added. Empty fields are left out. Tick **Keep each video's own date** to keep the original dates. Under **Extra tags** you can add your own, one per line, as `name=value`.

## Quality & Motion

![The Quality & Motion tab](images/video-quality.png)

**Quality**
- **High**: looks the same as the original, with the largest files. Good for keeping or editing further.
- **Balanced**: looks almost the same, with files about a quarter smaller.
- **Small file**: about half the size, with slightly softer fine detail. Good for uploads with a size limit.

**Smooth motion** makes movement look smoother by adding frames in between.
- **2×** and **4×** double or quadruple the frames; **60 fps** gives 60 frames a second.
- **Engine: Auto** uses RIFE on your graphics card, and FFmpeg where RIFE can't run.
- **Try 3 seconds** makes a short sample, so you can see the result before saving everything.

Saving takes longer with smooth motion, and the files get larger.

## Save

![The Save tab](images/video-save.png)

- **Save finished videos to**: leave it empty to save each video next to its original, or click **Browse…** to choose a folder.
- **File name ending**: added to each name. With `_logo`, `filename.mp4` is saved as `filename_logo.mp4`, so your original is never overwritten.

## Preview and Start

![The preview, play and Start](images/video-preview.png)

1. The **preview** shows the logo, text and colours on the selected video while you set them up. Drag the logo or text in it to move them.
2. **▶** plays the video with your changes.
3. **Start** saves every ticked video. The bar shows how far it has come, and **Cancel** stops it.

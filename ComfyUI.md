# ComfyUI

Kexvyn can send a picture's or clip's workflow **back to ComfyUI**, with your changes to the prompts or the seed, and ComfyUI makes a new version.

> **Experimental:** this is new and may not work with every workflow. It's **off until you turn it on**, and everything else in Kexvyn works without it.

**On this page:** [Turn it on](#turn-it-on) · [Generate again](#generate-again) · [Send a saved prompt](#send-a-saved-prompt) · [Follow and cancel jobs](#follow-and-cancel-jobs) · [Good to know](#good-to-know)

## Turn it on

![The ComfyUI section in Settings](images/settings-comfyui.png)

1. Start **ComfyUI**.
2. In Kexvyn, click the **gear** at the top right and choose **ComfyUI** in the list.
3. Tick **Connect to ComfyUI (experimental)**.
4. The list has **This PC** from the start, with ComfyUI's usual address, `http://127.0.0.1:8188/`. Click **Test** to see if it answers. If yours has another address, click **Change…**.

**ComfyUI on another computer:** click **Add…**, and give it a name and its address, for example `192.168.1.20:8188`. ComfyUI on that computer must be started with `--listen`. Anyone on your network can then use it, so only do that on a network you trust.

On the [Prompts](Prompts) page you now see a dropdown to choose which ComfyUI to use, and a monitor icon beside it: **green** when it's online, grey and crossed out when it isn't. Point at it to see more.

![The Prompts page with ComfyUI turned on](images/prompts-comfyui.png)

1. **Workflow**: the [workflow kept with the prompt](Prompts#the-comfyui-workflow)
2. **Send to ComfyUI…**: [make something new from the prompt](#send-a-saved-prompt)
3. **Queue**: [the jobs you sent](#follow-and-cancel-jobs)
4. The **monitor icon**, and the ComfyUI to use

## Generate again

Select a picture or clip on the [Feed](Feed) or in the [Gallery](Gallery) and click **Generate again…**, or click **Generate…** in the [viewer](Feed#the-viewer). The button is grey for a file without a ComfyUI workflow in it.

![The Generate again window](images/comfyui-generate.png)

1. Change the **positive** or **negative** prompt, if you like.
2. Choose the **Seed**:
   - **New**: another picture or clip from the same prompt
   - **Same**: only what you change in the prompts makes a difference
   - **My own**: type a number
3. Choose which ComfyUI to use.
4. Click **Generate**. The window stays open, so you can change something and send another version.
5. Here you see how far it is.

Your own file is never changed. ComfyUI saves the new one in its output folder, so it shows on the Feed if the Feed watches that folder.

## Send a saved prompt

On the [Prompts](Prompts) page, select a prompt and click **Send to ComfyUI…** beside its title. The same window opens with your saved texts, and uses the [workflow kept with the prompt](Prompts#the-comfyui-workflow). It works even if the picture or clip it came from is gone.

The model, steps and other settings are the workflow's own, not those listed under Settings on the page. The button is grey when the prompt has no workflow that can be sent.

## Follow and cancel jobs

![The Queue window](images/comfyui-queue.png)

**Queue**, on the Prompts page and in the Generate window, lists every job you sent since Kexvyn was started, with the newest at the top. It shows if a job is waiting, how far it is, and ComfyUI's own error if it failed.

- **Cancel job** (1) takes the job out of ComfyUI's queue, or stops it if it's running. Your other jobs in ComfyUI are not touched.
- **Clear finished** (2) takes jobs that are over off the list. The files they made are not touched.

Jobs you started in ComfyUI itself are not listed. They only count in "Waiting, 1 before it".

## Good to know

- Closing Kexvyn, or turning **Connect to ComfyUI** off, doesn't stop jobs you have sent. They go on in ComfyUI, but Kexvyn no longer lists them.
- Stopping a job that is running needs ComfyUI 0.3.60 or newer. With an older one, Kexvyn can only cancel jobs that are waiting.
- The bar starts again for each step of the workflow, and only moves back and forth for a step that doesn't say how far it is.
- If Kexvyn can't find where a workflow keeps its prompt or seed, the window says so, and that part can't be changed.
- ComfyUI needs the same models and custom nodes as when the file was made. If something is missing, you see its error.
- What is sent, and where: see [Privacy](Privacy#your-own-comfyui).

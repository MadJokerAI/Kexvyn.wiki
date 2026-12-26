# Prompts

**Prompts** keeps the prompts you want to use again. Each one has a **positive** and a **negative** prompt, a title, and copies of pictures and clips made with it, so you can see what it gives.

![The Prompts page](images/prompts-page.png)

1. Your **categories** and subcategories
2. Your **prompts**, as cards with a picture
3. The **title** and category of the selected prompt
4. Its **positive** and **negative** prompt
5. Its **pictures and clips**

## Where your prompts are saved

The first time Kexvyn starts, it asks where your Gallery, notes, projects and prompts are kept: one folder for everything, or a folder for each. If you haven't chosen a folder for prompts, the Prompts page asks:

- **In Documents**: the prompts get a folder of their own there, called **Kexvyn Prompts**.
- **Choose a folder…**: any folder you like.

You can change it later with **Change folder…** at the bottom of the page, or in Settings, under **Folders**. Prompts you already have stay in the old folder.

## Save a prompt from a picture or clip

This is the quickest way. Click **+ Prompt** on the **Feed**, in the **viewer** or in the **Gallery**.

![The Save as a prompt window](images/add-prompt.png)

1. Pick a **category** and a **subcategory**, or type the name of a new one. Kexvyn suggests the ones you used last.
2. Click **Save**. The button turns green for a moment when it's saved.

The positive and negative prompts that ComfyUI stored in the file are filled in, and a **copy** of the file is kept with them. If the file has no prompt stored in it, you get an empty one to write in.

If you select several files on the Feed, those with the same prompts share one saved prompt.

## Write a prompt yourself

1. Click **New prompt**, or press **Ctrl+N**.
2. Give it a **title**, and write the **positive** and **negative** prompt. Everything is **saved as you type**.
3. Click **Add files…**, or drop pictures and clips on the page, to keep copies of them with the prompt.

The small copy button above each prompt puts the whole text on the clipboard, ready to paste into ComfyUI.

**Right-click a picture or clip** in a prompt for two more choices:

- **Use its prompts** fills in the prompts stored in that file. If you have already written something, choose **Add below** or **Overwrite**.
- **Show its prompts** opens them in a small window, so you can copy parts of them while you write.

## Categories and subcategories

- **+ Category** makes a new category. Select a category and click **+ Sub** to make one inside it.
- **Move a prompt:** pick its category and subcategory in the boxes under its title, or drag its card onto one in the list.
- Click a category to see all its prompts, also those in its subcategories.
- **Rename** and **Delete** are for the one you selected. **Deleting a category never deletes your prompts**: they stay, without that category.

Click the **search** icon at the top (or press **Ctrl+F**) to search titles, prompts, settings and file names: **This prompt** or all of them, in every category or only the one selected.

## Delete a prompt

**Delete** above the cards moves the prompt, with its copies, to the Recycle Bin. **Undo** puts it back, until you close Kexvyn. Your original files are not touched.

## Settings with a prompt

A prompt can keep its **settings** too: model, LoRA, sampler, steps, CFG, seed and so on. Open the **Settings** line under Negative to see them, add your own, remove them or copy them all. **+ Prompt** fills them in from the file, and search finds them.

## The ComfyUI workflow

**+ Prompt** also keeps the file's ComfyUI **workflow** with the prompt, so you still have it if the picture or clip is gone. For a prompt you already have, right-click one of its files and pick **Use its prompts**.

The **Workflow** button, on the Settings line, saves it as a **.json** file, shows it in its folder, or removes it. Drag the saved file into ComfyUI to open the workflow. Its texts are those it was made with, not what you changed in Kexvyn later. The button is grey when the prompt has no workflow.

With [Connect to ComfyUI](ComfyUI) turned on, **Send to ComfyUI…** beside the title makes a new picture or clip from your saved prompt.

## Which prompt does Kexvyn read?

Kexvyn reads what ComfyUI stored in the file. It doesn't guess from the picture. If a workflow has several texts, a node titled **Positive** or **Prompt** goes first. After that, Kexvyn follows the sampler's **positive** and **negative** connections.

If the wrong text shows up, give the right node the title **Positive** in ComfyUI. Pictures you make after that are read correctly.

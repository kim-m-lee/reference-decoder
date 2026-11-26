![Reference decoder](cover.png)

# Reference decoder

**A Claude skill that turns a reference photograph into a paste-ready prompt for AI image models, and tells you *why* the image works.**

Works with **GPT Image (ChatGPT), Nano Banana, Seedream and Midjourney.**

> 📷 **Made for photographs:** ads, product shots, portraits, interiors, food, fashion, lifestyle. Illustrations, 3D renders and graphic layouts get a best-effort description for now. Proper support is planned for version 2.

---

## The problem

A client sends an ad they own and says *"Can we recreate this with AI?"* You upload it to an image model with "make something like this", and it drifts. The light changes, the angle changes, the person looks different, and it's off-brand.

The fix is a prompt that describes the image the way a photographer would set it up. But writing one by hand takes ages, and every model wants it written differently. Midjourney wants short phrases and settings at the end. GPT Image and Nano Banana want full sentences.

## What it does

Upload an image and ask for a prompt. The skill:

1. **Reads the image like a photographer:** shot, subject, set, light, finish and format.
2. **Checks rights** in one line, only if it looks like a published ad or someone else's photo.
3. **Asks one question, with its suggestions filled in:**
   > **Keep:** low close-up, hard late sun from the right, warm grade
   > **Change:** the bottle (your perfume)
   > **Model:** Nano Banana Pro? **Attaching the reference?** (I'll assume not) **Any other images**, like your product photo?

   You say yes or change one thing.
4. **Writes the prompt**, formatted for your model, in one block ready to copy. If you're attaching images, it starts with one label line for each ("Image 1: use for the bottle's shape and label only"), so the model knows what to take from each one.
5. **Explains why it works:** the two or three choices that make the image land, plus one tip about what your chosen model tends to get wrong.

## Why "what stays and what changes"

Most image-to-prompt tools either copy the picture or copy the style. Real client work is usually somewhere in between: *same shot and light, their product*. So instead of fixed modes, the skill suggests what to keep and what to change, and you adjust it.

## Model notes from real testing

The skill comes with notes on each model from hands-on spec and client work. For example:
- **GPT Image** gets labels and packaging text right where others garble them.
- **Nano Banana Pro** has the most realistic light and skin, but misspells small print.
- **Seedream** keeps a face well, but ignores reference poses.

It uses these to suggest the right model for your image, and to warn you before you waste a generation.

## How to install

**In the Claude app (claude.ai or desktop):**
1. Download this repo: green **Code** button, then **Download ZIP**.
2. Upload the `reference-decoder` folder (zipped) to Claude as a skill (Settings → Capabilities → Skills).
3. Start a chat, upload a reference image and ask: *"Give me a prompt for this."*

**In Claude Code:** copy the `reference-decoder` folder into `~/.claude/skills/`.

## Who it's for

Creatives and marketers who need to recreate or match a reference image with AI, especially for client work, where "close enough" isn't.

## Limits

- **It writes prompts. It doesn't generate images.** Results depend on the model on the day.
- **Logos and small text:** it leaves space for them rather than asking the model to draw them. Add the real artwork afterwards.
- **Midjourney notes** cover formatting only for now, not tested tips yet.
- **Rights are your call.** It asks, but it can't check.
- **Photographs only, for now.** Illustrations, 3D and graphic layouts get a best-effort description.

## Roadmap

- [ ] Version 2: proper support for illustrations, 3D renders and graphic layouts (medium, line, texture, palette, layout)
- [ ] Hands-on tested tips for Midjourney

---

Made by [Kim Lee](https://kimmlee.com), an AI creative who builds tools for brand and creative teams.

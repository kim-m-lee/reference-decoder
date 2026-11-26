# Model notes

How to format the prompt for each model, and what each tends to get wrong. Unless a section says otherwise, the "strengths and watch-outs" come from hands-on testing on real spec and client work in 2026. Models change often, so treat these as starting points.

Pick the model from what the image needs:

| If the image has… | Suggest |
|---|---|
| Text that must be right (labels, packaging, signage) | GPT Image |
| A real product placed into a scene | GPT Image |
| A person whose face must stay the same | Seedream or GPT Image |
| The most realistic light and skin, with no small text | Nano Banana Pro |
| Quick, cheap tests and combining images | Nano Banana (standard) |
| An arty, stylised look | Midjourney |

---

## GPT Image (in ChatGPT, or via other tools)

**How to write for it:** plain, complete sentences, like briefing a photographer. It follows detailed instructions well, so the full Shot → Format order works as written. Put any text that must appear in quotes, exactly as it should be spelt.

**Strengths:** gets text and labels right where other models garble them. Best at placing a real product into a scene with believable light. Good at small, targeted edits that leave everything else alone. Holds a face and a printed pattern together well.

**Watch out for:** some versions don't offer every aspect ratio (e.g. no 4:5, so use 3:4 and crop). It's slower and costs more than Nano Banana.

## Nano Banana (Google Gemini image models, including Pro)

**How to write for it:** plain sentences, the same style as GPT Image. Set the aspect ratio in the tool's settings, not the prompt, and always set it, because "auto" can crop to an unexpected shape.

**Standard version, strengths:** fast and cheap, so it's good for testing. Good at combining images when text doesn't matter.
**Standard version, watch out for:** when given reference images, it copies the first one almost pixel for pixel, so it can't remove a flaw that's in the source. Defaults to a lower resolution, so set it higher for small detail like jewellery.

**Pro version, strengths:** the most realistic light and skin.
**Pro version, watch out for:** misspells small print. Faces drift in full-body shots. It costs more. Without exact framing proportions, it pulls back to a wider shot with extra headroom, and it brightens moody references towards a stock-photo look. It also saturates soft colours, so pin them by comparison. With framing given as proportions, it matched a reference's layout closely in testing. It ignores which hand to use, even when told the side, so if that matters, attach a pose reference or fix it with one targeted edit.

## Seedream

**How to write for it:** plain sentences. Keep the subject and pose description short and clear near the start.

**Strengths:** high-detail realism, and keeps a person's identity well.

**Watch out for:** it ignores reference poses, and copies the composition of any strong scene image you give it. If the pose matters, describe it in words and don't rely on a pose reference.

## Midjourney

*Not yet tested hands-on for this skill. These are general formatting rules only.*

**How to write for it:** shorter descriptive phrases separated by commas, most important first. Long instructional sentences get partly ignored. Settings go at the very end:
- `--ar 4:5` sets the aspect ratio
- `--style raw` gives a more photographic, less stylised look, which suits ad recreations
- `--no text, logo` removes elements. Use it sparingly.

**Watch out for:** small text and exact product details. Midjourney is best for mood and style, not for matching a specific product.

---

## Rules that apply to every model

- **Keeping a specific person? Use their reference image, not a description.** If you have a photo of them, say "use the reference for the person's face". Writing out features ("freckles, green eyes") makes the face drift. (Casting a *new* person is different: there, a short casting description is right.)
- **In shots that show only hands** (a product held, a hand on a table), say whose they are: age, skin tone and gender, never just "a hand".
- **Avoid mood words like "luxury", "premium" or "beauty".** They pull every model towards the same generic look. Describe what makes it feel premium instead (materials, light, space). Factual category words like "business-class" or "five-star hotel" are fine.
- **Hands holding things, and cables:** fingers and wires are where most models go wrong. Keep the pose simple, and check this area first when the result comes back.
- **Logos and brand marks:** leave a clean space and add the real artwork afterwards. Models invent fake logos and small print.

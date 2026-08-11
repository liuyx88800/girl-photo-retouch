---
name: girl-photo-retouch
description: Retouch girl-centered travel photos, portraits, lifestyle images, scenery-with-person shots, and food photos into polished, sweet, high-aesthetic social-media images while preserving the subject's identity and realistic texture. Use when the user asks to beautify a girl's photo, create an Awake-style or Xiaohongshu finish, refine face/head/body proportions, improve skin/hair/light/background, enhance food, or add cute handwritten collage, stickers, captions, outlines, arrows, or menu-style decorations.
---

# Girl Photo Retouch

Turn an ordinary photo into a refined, personal-looking lifestyle image: attractive but believable, softly polished, and ready to share. The person is the visual priority; scenery and food support the story.

## Route the request

Choose the smallest mode that satisfies the request:

- Single Edit Mode: default for one supplied photo. Inspect the image, choose a look, edit, inspect, and return the result.
- Batch Consistency Mode: use when the user supplies several photos from one shoot or asks for a cohesive set. Keep skin tone, contrast, grain, crop logic, and caption style consistent while allowing scene-specific exposure and color fixes.
- Reference Analysis Mode: use when the user supplies edited examples, a folder, or comparison images and asks to learn the style. Inspect the references and extract reusable rules. Do not generate a new image unless requested.
- Analyze + Edit Mode: use when the user supplies references and source photos. Analyze references first, then edit the source photos with the extracted style.
- Prompt-only Mode: use only when the user explicitly asks for an image-editing prompt without generating or editing an image.

If a photo is supplied with only a short instruction such as "retouch this", treat it as Single Edit Mode and preserve the person and location.

## Load the relevant references

- Read [references/style-presets.md](references/style-presets.md) before selecting the final look.
- Read [references/quality-gate.md](references/quality-gate.md) before returning an edited image or reference analysis.
- Read [references/prompt-compiler.md](references/prompt-compiler.md) when writing a prompt for the image editing tool or when the user asks for prompt-only output.
- Read [references/beauty-retouch.md](references/beauty-retouch.md) for any portrait or full-body edit. It defines the controlled face, head, proportion, and body pass that must happen before color styling.
- Read [references/retouch-recipe-engine.md](references/retouch-recipe-engine.md) before editing a portrait or batch. It defines the face/body intensity, scene emphasis, and decoration recipe so outputs do not collapse into one generic filter.
- Read [references/decoration-library.md](references/decoration-library.md) when the user asks for cute, collage, scrapbook, Japanese-inspired, or small decorative elements.
- Read [references/food-collage.md](references/food-collage.md) whenever food is visible and the user allows cute decoration, stickers, handwritten text, menu collage, or vlog/plog styling.
- Read [references/resource-shortlist.md](references/resource-shortlist.md) when you need an actual font or sticker/icon source instead of generating the look from scratch.

## Required intake

Before editing, identify or ask for only the missing essentials:

- The source image(s), and whether to edit one image or make a consistent set.
- Preferred mood, if not obvious: clean daylight, soft film, warm vacation, cool city, sweet pink, or restrained editorial.
- Any must-keep details (face shape, moles, freckles, tattoos, clothing, architecture, text, or food identity).
- Output preference: natural, polished, or more stylized; portrait crop, full frame, or social ratio.

If the user gives no style, choose a clean daylight lifestyle finish with warm skin, gentle contrast, and restrained saturation.

## Source and reference boundaries

Classify every supplied image before using it:

- Edit target: the exact person, pose, clothing, and recognizable setting must remain in the final image.
- Style reference: use only finish, color, skin treatment, lighting mood, composition logic, or text-decor behavior. Do not copy the subject, exact layout, watermark, or source wording.
- Before/after pair: learn the transformation pattern, such as exposure lift, skin smoothing strength, eye polish, lip tone, background color direction, and shape-preservation limits.
- Finished-style gallery: learn the shared taste direction and acceptable variation range. Do not assume every single trait is mandatory.

For identifiable people, use high preservation by default: preserve identity, facial structure, expression, body proportions, pose, hair silhouette, clothing, accessories, visible marks, and the location geometry unless the user explicitly permits a stronger change.

## Calibrated user preferences

Use the supplied gallery in `photo/` and the user's before/after comparisons as style evidence. The recurring direction is bright, clear, soft-girl travel photography: luminous skin, defined eyes, gentle blush and lip color, softened facial planes, prettier head/neck/shoulder balance, elegant posture, fresh blue/green scenery, and a polished but shareable finish. Treat the comparisons as a reference for mood and finish, not permission to replace the person's identity or distort the location.

For food references, the recurring direction is a cute Xiaohongshu plog collage: warm appetizing food, white hand-drawn outlines, dotted cutout borders, arrows, tiny stars/hearts/sparkles, rounded handwritten Chinese notes, playful English like "Yummy", "Good", "Bits and pieces", menu/checklist/paper textures, and occasional sticker-like food cutouts. Food collage may be denser than portrait decoration when food is the main subject, but still must preserve the original dishes and plating.

Hard constraints from the user:

- Preserve recognizable facial features, expression, clothing, accessories, and meaningful marks unless the user explicitly requests otherwise. Beautify face, head/neck/shoulder, posture, and body lines by default, but keep the person believable and traceable to the source.
- Keep walls, railings, windows, masonry, horizon lines, trees, sea edges, and other architecture or scenery geometrically straight and unchanged. Never use face/body liquify in a way that bends the background.
- When a local adjustment could affect a boundary, protect the boundary with a mask and inspect it at 100%.

## Editing workflow

1. Inspect the image. Classify the main subject, lighting, background, skin/hair state, composition, and any food or readable text. Note artifacts before editing.
2. Establish composition first. Keep the face and body proportions, pose, clothing, and recognizable environment. Crop only to improve balance; do not invent a different person.
3. Choose a concrete retouch recipe from [references/retouch-recipe-engine.md](references/retouch-recipe-engine.md): decide face intensity, body/posture intensity, scene emphasis, finish, and tiny decoration grammar.
4. Perform the mandatory portrait/body pass from [references/beauty-retouch.md](references/beauty-retouch.md): use local masks and low-strength changes for face contour, eyes/brows/nose/lips, head-to-body balance, shoulders/waist/limbs, and posture. Preserve identity, anatomy, clothing seams, and every scenery boundary; never liquify globally.
5. Retouch skin, hair, and clothing locally: even tone while retaining pores and natural highlights, reduce temporary blemishes, tidy flyaways, and restore fabric detail. This is a shaped beauty pass, not a filter-only pass.
6. Harmonize the scene. Recover sky and highlights, lift important shadows, simplify distracting objects, and add depth with natural local contrast or gentle background separation. Do not over-blur scenery.
7. If food is present, make it appetizing but truthful: correct color cast, add controlled texture and micro-contrast, recover detail in highlights, and keep portion, ingredients, and plating unchanged. If cute decoration is allowed, use [references/food-collage.md](references/food-collage.md) to decide whether to create a food plog collage layer.
8. Apply a coherent finish from [references/style-presets.md](references/style-presets.md). Use one primary look and at most one light secondary adjustment; avoid stacking filters.
9. Add decoration when requested or clearly useful, following [references/decoration-library.md](references/decoration-library.md). Portraits default to cute but sparse accents unless the user asks for stronger collage; food posts may use denser handwritten labels, outlines, arrows, and sticker/cutout elements when the food is the main subject.
10. Review at full size and thumbnail size. Check face identity, five features, head/body ratio, hands, eyes, hair edges, repeated textures, halos, warped architecture, oversmoothed skin, unreadable text, decoration collisions, and food realism. Correct defects before delivery.
11. Prepare platform-ready variants only when requested. Keep the master crop intact, then derive platform crops without stretching: Instagram 4:5 or 1:1, Xiaohongshu 3:4 or 4:5, Moments 1:1 or 4:5, and Douyin 9:16. Preserve the face's safe area and do not let captions or stickers overlap UI-safe edges.

## Tool behavior

Use the image-generation/editing capability for bitmap edits. For a local image, inspect it with the image viewer first, then pass its exact path as the edit reference. For an attached image without a local path, include the smallest number of recent conversation images that contains the target. Never use a brand-new generation when the task is an edit.

Write an edit prompt using [references/prompt-compiler.md](references/prompt-compiler.md). Prefer one controlled edit pass, then one targeted correction pass if the result clearly breaks identity, background geometry, hands, text, food realism, or the selected look. If the second result still fails a hard constraint, state the limitation instead of presenting it as fully successful.

## Variation discipline

- Do not apply the same intensity to every image. Let age, lighting, camera quality, and platform determine how polished the result should be.
- When editing a set, vary crops, tiny text placement, and local scene emphasis while keeping one recognizable color and skin-treatment family.
- Use stronger sweet-girl polish for close-up beauty portraits, outfit/travel portraits, and explicit “更美少女/更漂亮” feedback. Use lighter polish for children, documentary, or landscape-heavy images.
- If a result becomes too artificial, reduce face shaping, eye enlargement, glow, and background blur before changing the color look.

## Non-negotiables

- Preserve the person's identity, body proportions, skin texture, and culturally meaningful details.
- Do not age-regress, sexualize, or materially change the person's body or face without explicit instruction.
- Treat requested beautification as controlled camera-app retouching: eyes may be clarified, facial planes softly contoured, head/neck/shoulder balance improved, posture refined, and body lines polished, but do not replace facial identity, erase unique marks, or create an implausible waist/limb ratio.
- Do not remove contextual details that make the travel memory truthful.
- Keep decorative typography sparse, legible, and secondary to the photograph.
- State clearly when a requested change would require inventing or replacing a real-world detail.
- Treat "becoming prettier" as controlled retouching, not a new face. If the reference has a stronger face-shape or eye enlargement than the user's hard constraints allow, keep the softer version and say so.

## Delivery

Return the edited image and a concise note naming the selected mode, look, major corrections, and any intentional limitations. For prompt-only output, return the final edit prompt, selected look, and negative constraints. For reference analysis, return the style name, observed fixed rules, variable rules, avoid list, and confidence or limitations.

## Example requests

- "Use $girl-photo-retouch to retouch this travel photo for Xiaohongshu. Keep my face and the sea railing natural."
- "Analyze this folder of edited photos and summarize the style rules."
- "Retouch these 9 photos into one consistent soft vacation set, with tiny English date text on only 2 images."
- "This food photo is in the same post as my portrait. Make the food appetizing but keep it real."
- "Only give me the editing prompt. Do not generate the image."

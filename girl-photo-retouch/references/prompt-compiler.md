# Prompt compiler

Use this structure when writing an edit prompt for the image tool. A global color filter is never enough; the prompt must explicitly request a localized face/body retouch pass before any preset or color finish.

## Prompt order

1. State the target image, mode, and output platform.
2. Lock preservation: identity, expression, pose, clothing, marks, scenery geometry, horizon/railings/walls/trees/water edges, and food layout if present.
3. Add the recipe line from `retouch-recipe-engine.md`.
4. Request the mandatory localized beauty pass before color: facial planes, five features, head-to-body balance, posture, and body contours.
5. Request skin, hair, clothing, and detail cleanup with natural texture retained.
6. Request scene or food improvements that support the subject.
7. Apply one selected style preset as the final finish only.
8. Add tiny decoration/collage elements only if suitable or requested.
9. Add negative constraints and quality checks.

## Region-by-region prompt template

Retouch this image for [platform] in a polished [preset/style name] look. Keep the same person, expression, pose, clothing, accessories, visible marks, and real location. Preserve all background geometry: [walls/railings/windows/horizon/tree branches/water edges/architecture/food plating] must stay straight, truthful, and unchanged.

Recipe: face=[natural lift/pretty portrait/sweet-girl beauty/flash beauty], body=[preserve-first/soft balance/full-body polish/sweet proportion polish], scene=[subject glow/vacation freshness/editorial realism/food companion/cute food plog], decor=[no decor/tiny caption/sweet micro-collage/travel diary mark/cute sticker collage/food menu collage].

First perform a localized, masked portrait retouch, not a filter-only treatment:

- Face and head: keep identity, face outline, expression, and age. Use subtle light-and-shadow contouring on the forehead, cheekbones, jaw, nose bridge, under-eye area, and chin. Improve facial balance without creating a generic V-line or doll face.
- Eyes, brows, nose, lips: clarify catchlights, reduce tired shadows, refine eyelid/brow neatness, gently define the nose and lip color/edge. Keep eye spacing, nostrils, mouth shape, teeth, and natural asymmetry recognizable.
- Head-to-body, neck, shoulder, and posture: improve lens-caused imbalance, awkward posture, compressed neck/shoulders, and unflattering stance so the person reads more sweet and elegant. Keep body type truthful. Avoid making the head tiny, neck too long, waist impossible, arms/hands distorted, or shoulders unnaturally narrow.
- Body and clothing: softly streamline shoulder slope, collarbone light, arm/waist/leg lines, posture compression, fabric wrinkles, and harsh shadows while preserving clothing seams, straps, jewelry, hands, joints, and limb anatomy.
- Skin and hair: even tone, soften temporary blemishes, keep pores and natural highlights, tidy flyaways, and retain hair silhouette.

Then improve the scene: [open shadows/recover sky/protect highlights/freshen foliage/water/stone/room tones/food texture]. If food is visible, make it appetizing with local warmth, texture, and separation while preserving ingredients, portion, and plating.

Apply [preset/style name] only as the final color and texture finish: [brief preset traits]. Add [text/decor], if suitable. For portraits, use cute handwritten words, stars, hearts, bows, dotted frames, paper tape, or small stickers without covering face/body lines. For food-led images, do not simply annotate the original photo. Create a Xiaohongshu food-plog collage by extracting selected dishes as cutout stickers, selectively omitting clutter, rotating and rearranging them on a warm paper/menu or softened-photo background, using sparse/dense rhythm, irregular or broken thin outlines, slim arrows, thin fresh handwritten tasting notes, tiny hearts/stars/sparkles, and small paper labels. Place decor intentionally and never cover the face, body lines, key food ingredients, or important scenery.

Return a realistic polished image that feels hand-retouched in a social app, with visible localized beauty work plus a coherent finish.

## Compact prompt template

Use this only when the image tool needs a shorter prompt:

Retouch this image for [platform] in [preset/style]. Preserve identity, expression, pose, clothing, marks, and all scenery/food geometry. Before color, do a localized masked beauty pass: sweet-girl face contour, eyes/brows/nose/lips polish, head/neck/shoulder and head-to-body balance, graceful posture, truthful body/clothing line refinement, skin tone cleanup, hair tidy. Keep anatomy and background straight; no global liquify, no new person, no filter-only result. Then improve [scene/food/color goals]. Add cute scrapbook decor if suitable; for food, extract selected dishes, omit clutter, rearrange as sticker/menu collage, use fine dotted outlines, slim arrows, thin handwritten notes, and varied sparse/dense layout. Output a realistic hand-retouched social-media photo.

## Negative constraints

Add short negatives when needed:

- do not change face identity
- do not warp background geometry
- do not over-blur scenery
- do not over-smooth skin
- do not use a filter-only treatment
- do not skip face, head, posture, or body refinement
- do not enlarge eyes mechanically
- do not create a generic V-line, tiny waist, or doll face
- do not alter head-to-body ratio beyond a subtle lens correction
- do not shrink shoulders, lengthen neck, or slim limbs enough to look implausible
- do not bend clothing seams, fingers, jewelry, railings, tree trunks, waterlines, or walls
- do not add large sticker packs
- do not cover the face, hands, waistline, neckline, food, or scenic focal point with decor
- do not make food collage random, unreadable, or unrelated to the dish
- do not merely draw labels on top of the untouched original food photo
- do not use one thick identical font across all food notes
- do not fill every empty space; preserve sparse areas
- do not change food ingredients or plating

## Self-check before sending

Before returning an edited result, inspect whether the result actually contains localized portrait work. If only exposure, color, contrast, grain, or glow changed, run one correction pass focused on face/head/body and tiny decor. Reject or correct results with warped scenery, generic facial identity, plastic skin, implausible body shape, broken hands, bent clothing lines, or decorations that look pasted-on and heavy.

## Prompt-only output

If the user wants only a prompt, return:

- the final prompt
- the selected preset
- one short note on why that preset fits

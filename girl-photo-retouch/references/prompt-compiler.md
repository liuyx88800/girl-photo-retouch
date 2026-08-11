# Prompt compiler

Use this structure when writing an edit prompt for the image tool.

## Prompt order

1. State the target image and mode.
2. State the selected look or preset.
3. State what must be preserved.
4. State the concrete retouch goals.
5. State what must not change.
6. State whether text or decoration is allowed.
7. State the output platform if relevant.

## Prompt template

Retouch this image in a [preset/style name] look for [platform]. Preserve the person's identity, expression, pose, body proportions, clothing, and visible marks. Improve [skin, hair, light, color, food, or scene]. Keep [walls/railings/windows/horizon/architecture/food layout] geometrically true and unchanged. Add [text/decor], if requested, as a small secondary detail only. Do not invent a different person or distort the location. Return a polished, realistic image.

## Negative constraints

Add short negatives when needed:

- do not change face identity
- do not warp background geometry
- do not over-blur scenery
- do not over-smooth skin
- do not add large sticker packs
- do not change food ingredients or plating

## Prompt-only output

If the user wants only a prompt, return:

- the final prompt
- the selected preset
- one short note on why that preset fits

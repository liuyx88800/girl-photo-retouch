# Beauty retouch pass

Run this pass before applying a global preset. Work with separate masks for face, hair, neck/shoulders, torso, arms/hands, legs, clothing, and background.

## Face and five features

- Face contour: soften harsh shadow under cheekbones/jaw and use a restrained highlight on forehead, bridge, cheek high points, and chin. Keep the original face shape; no generic V-line.
- Eyes and brows: clean redness and tiny distractions, lift catchlights/clarity slightly, preserve eye size, eyelid fold, gaze, and brow character. Do not enlarge both eyes mechanically.
- Nose: shape only with light/shadow; keep bridge width, nostril shape, and perspective.
- Lips: restore natural lip separation and a small rosy lift; preserve lip volume, asymmetry, and expression.
- Skin: remove temporary blemishes and color blotches, retain pores, fine lines, freckles, moles, and natural highlight transitions unless the user explicitly identifies them as unwanted.

## Head, proportions, and posture

- Head: tidy flyaways, restore edge detail, and correct camera-induced tilt. For sweet-girl edits, allow a small beauty-camera style head balance: slightly neater hair volume, cleaner face/hair boundary, and a more flattering head angle. Do not change hairline or face identity.
- Head-to-body balance: if the source is distorted by lens, crop, wide-angle perspective, or awkward pose, make a subtle local correction so the head, neck, shoulders, and torso read prettier and more balanced. Avoid a tiny head, long neck, or model-body replacement. Never use a full-frame warp.
- Neck and shoulders: refine the neck shadow, shoulder slope, collarbone light, and shoulder width so the head/neck/shoulder triangle looks elegant. Keep straps, necklaces, collars, and shoulder seams aligned.
- Posture: gently align a slumped shoulder, compressed torso, forward neck, or awkward arm angle when anatomy and clothing seams remain continuous.
- Body: use low-to-medium beauty contouring on waist, arms, legs, shoulder line, hip/dress transition, and stance. Aim for elegant, camera-app style polish while keeping body type, tattoos, clothing fit, hands, fingers, and joints truthful.

## Sweet-girl default

When the user asks for “更美少女”, “醒图感”, “漂亮一点”, or similar, default to medium perceived beautification rather than minimal correction. Use a visible but believable improvement: clearer eyes, cleaner face planes, softer jaw/cheek shadows, a slightly slimmer and cleaner face contour, smoother head/neck/shoulder ratio, more graceful posture, and neater body lines. Preserve identity and scenery boundaries even at this stronger setting.

## Water-shine skin

For the user's reference images, aim for a soft water-shine finish rather than matte skin. Use translucent skin tone, controlled cheek and nose bridge highlight, a faint glossy sheen on the forehead and cheeks, luminous collarbone/shoulder light, and clean bright speculars that still keep pores and texture believable. Avoid greasy shine, waxy skin, and heavy glitter. The result should feel moist, luminous, and fresh, like a polished phone-app portrait after a careful beauty pass.

## Stronger face/body contour

When the user wants a more obvious “after” effect, use a stronger but still truthful contour pass: refine cheekbone-to-jaw transitions, slightly reduce facial width in flattering angles, clarify chin and jawline softness, smooth shoulder slope, and gently improve waist/arm/leg silhouette only where the pose and clothing naturally allow it. Do not create a doll face, hollow cheeks, or a body that no longer matches the source.

## Safety and intensity

Default intensity is light-to-medium (roughly 15–25% perceived change) for the user's girl-photo style. Medium (25–35%) is allowed for close beauty portraits, full-body outfit/travel shots, or explicit “more pretty / more soft-girl” feedback. Stop and preserve the source when a mask touches architecture, railings, horizon, tree branches, patterned clothing, or food edges. Inspect edges at 100% and compare the eyes, nose, mouth, hands, head/neck/shoulder triangle, garment seams, highlight rolloff, and waist/hip silhouette against the source.

## Prompt language

Ask for: “localized, masked, anatomically plausible beauty retouch; preserve identity and unique marks; subtle contour through light and shadow; no global liquify.”
Avoid: “perfect face,” “doll face,” “dramatic V-line,” “tiny waist,” “huge eyes,” “change facial structure,” or “reshape the body.”

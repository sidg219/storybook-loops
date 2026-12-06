# storybook-loops

Storybook characters and short animated loops.


## Default 10-second animation and narration flow

- Divide the requested runtime into exact 10-second scenes unless the user specifies another duration.
- For every scene, provide a Text-to-Image starting-frame prompt followed immediately by a true 10-second Image-to-Video multishot prompt.
- Use two or three hard-cut shots with visible physical animation: character steps, hands, facial reactions, cloth, hair, props, animals, water, weather and motivated camera movement.
- Do not accept a static pose, slideshow effect, zoom-only motion, particle-only motion or rain-only motion as animation.
- Keep narration separate from all visual prompts. Compile one continuous, scene-aligned narration track in VoiSpark, with one paragraph per scene, then verify its duration against the completed timeline.
- Check that scene count × 10 seconds equals the final runtime before export.

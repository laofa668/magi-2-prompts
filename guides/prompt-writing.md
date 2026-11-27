# A small workflow for writing video prompts

## Start with an observable action

Use this scaffold as a drafting aid:

```text
[Subject] performs [one action] in [setting].
The camera [one movement or a locked position].
[Lighting, atmosphere, and material details].
```

Describe physical movement instead of asking the model to express an abstract feeling. For a short clip, one readable action is a useful starting constraint.

## Separate the scene from the controls

Set duration, aspect ratio, and resolution in the generation interface when available. Mentioning them in a prompt does not guarantee the model will follow them. Add dialogue or sound only when the chosen model supports it and audio is enabled.

## Adapt image-to-video prompts

Let the reference image establish appearance and composition; focus the text on movement. Start with a clear image you have permission to use. Test a locked camera before adding camera motion if the subject drifts.

## Iterate with a reason

If movement is hard to read, simplify the action. If the camera distracts, lock it. If the framing works, change lighting in a separate attempt. Keep unsuccessful results in your test notes instead of presenting only a selected clip as typical performance.

## Learn from attributed examples

Consult the [external resources](../EXTERNAL-EXAMPLES.md) for model-specific guidance. These exercises are independent templates, not copies of those publishers' prompts. Browse the [website examples](https://magi-2.pro/prompts) for a separate collection with playable videos and reference images.

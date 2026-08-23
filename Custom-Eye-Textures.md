# Custom Eye Textures

[← Custom Skin Textures](https://github.com/Luke100000/minecraft-comes-alive/wiki/Custom-Skin-Textures)

> [!WARNING]
> This eye texture format is not released yet. This page documents the upcoming format so resource pack authors can prepare for it. Details may still change before release.

MCA can recolor selected pixels in a custom villager eye while leaving the rest of the PNG exactly as painted.

The basic rule is simple:

> Paint normal, untinted pixels normally at alpha `255`. Use alpha `254` only on iris pixels that MCA should recolor.

There is no separate fixed-color alpha marker.

# Quick setup

1. Copy an existing MCA eye or [download the 64x64 example template](images/custom-eye-template.png).
2. Put it at `assets/[yourNamespace]/skins/face/normal/my_eye.png`.
3. Leave fixed pixels at normal alpha `255`.
4. Set tintable iris pixels to alpha `254` and use one RGB channel for their tone.
5. Add the texture to `assets/[yourNamespace]/eyes/normal.json`.
6. Reload resource packs with `F3 + T` or restart the game.

That is enough for a normal custom eye. You do not need separate PNGs for blue, green, brown, or custom RGB eyes.

# File structure

A simple resource pack can look like this:

```
assets/example/eyes/normal.json
assets/example/skins/face/normal/my_eye.png
```

`example` is your resource pack namespace.

Add the eye to `assets/example/eyes/normal.json`:

```json
{
  "replace": false,
  "textures": [
    "example:skins/face/normal/my_eye.png"
  ]
}
```

Keep `replace` set to `false` if you only want to add eyes. Setting it to `true` replaces eyes loaded before this file.

# Painting the PNG

The eye PNG is a normal 64x64 RGBA texture. Alpha `254` is the only special pixel value used by the tint system.

| Alpha | Meaning |
| --- | --- |
| `0` | Transparent |
| `254` | Tintable eye-color mask |
| `255` | Normal fully opaque pixel; RGB stays as painted |

Other alpha values are ordinary transparency. They are not MCA markers.

Use normal alpha `255` for the sclera, pupil, eyelashes, outlines, and any other pixels that should keep their painted RGB color. Use alpha `254` only where the villager's eye color should appear.

Here is a real MCA eye mask enlarged so the pixels are easy to see:

![A marked MCA eye texture enlarged with nearest-neighbor scaling](images/custom-eye-mask-example.png)

The white, gray, and black parts are normal fixed pixels. The colored mask pixels are tintable. The original working file is only 64x64 pixels: [open or download the template](images/custom-eye-template.png).

## Tint mask colors

Every alpha `254` pixel uses exactly one RGB channel:

| RGB channel | Tone |
| --- | --- |
| Red | Shadow |
| Green | Main eye color |
| Blue | Highlight |

The value of that channel controls the mask strength from `1` to `255`. Do not mix two or three RGB channels on the same tintable pixel.

Examples:

| Pixel | RGBA value |
| --- | --- |
| Fixed off-white sclera | `254, 251, 249, 255` |
| Full shadow | `255, 0, 0, 254` |
| Full main color | `0, 255, 0, 254` |
| Full highlight | `0, 0, 255, 254` |
| Half-strength main color | `0, 128, 0, 254` |
| Transparent | `0, 0, 0, 0` |

The red, green, and blue mask colors are not the final colors shown in game. MCA replaces them with the selected eye-color tones at runtime.

![A real MCA eye showing its marked PNG beside the rendered blue eye](images/custom-eye-three-tone-example.png)

The same texture can therefore be rendered with very different eye colors:

![The same eye texture rendered as blue, green, and brown eyes](images/custom-eye-color-examples.png)

# Where the eye color comes from

The PNG controls the eye's shape, fixed artwork, and tint shading. The actual eye color comes from the villager.

For a normal villager, MCA uses the villager's genetic or selected eye color. If the villager has Heterochromia, MCA applies the same mask separately using the villager's left and right eye colors.

The texture itself does not define a hard-coded heterochromia pair. A resource pack therefore cannot make one PNG always mean, for example, “blue left eye and green right eye.” Those colors belong to the villager, not the texture.

For each selected eye color, MCA creates three tones automatically:

* Main uses the selected color as-is.
* Shadow is darker.
* Highlight is lighter, toward white.

This works with arbitrary RGB colors, including colors chosen in the villager editor.

# Fully fixed-color eyes

If an entire eye should always keep its painted colors and has no tintable pixels at all, register it with `"fixed_color": true`:

```json
{
  "replace": false,
  "textures": [
    {
      "id": "example:skins/face/normal/fixed_eye.png",
      "fixed_color": true
    }
  ]
}
```

Paint that PNG normally. It does not need any alpha `254` pixels.

You do not need `fixed_color` for an ordinary tintable eye. Normal alpha `255` pixels in a tintable eye already keep their painted colors.

# Gender-specific eyes

If an eye should only be available to one gender, use an object instead of a plain texture string:

```json
{
  "replace": false,
  "textures": [
    {
      "id": "example:skins/face/normal/female/my_eye.png",
      "gender": "female"
    },
    {
      "id": "example:skins/face/normal/male/my_eye.png",
      "gender": "male"
    }
  ]
}
```

Valid values are `female`, `male`, and `neutral`. You can also leave `gender` out if the eye should be available normally.

# Advanced: custom tone overrides

Most resource packs do not need `tone_overrides`.

It lets one exact selected eye color use custom shadow, main, and highlight colors instead of MCA's automatic three-tone calculation. MCA uses this for some built-in palettes whose original shading does not follow the normal formula.

```json
{
  "replace": false,
  "textures": [
    {
      "id": "example:skins/face/normal/special_eye.png",
      "tone_overrides": {
        "#53351d": {
          "shadow": "#53351d",
          "primary": "#7a4d2b",
          "highlight": "#f2dfd1"
        }
      }
    }
  ]
}
```

The key, here `#53351d`, is the exact eye color selected by the villager. If that selected color has no override, MCA uses the normal automatic tones.

All colors use `#RRGGBB` format, and each override needs `shadow`, `primary`, and `highlight`.

# Existing resource-pack eyes

Existing eye textures are still supported.

If a PNG has no alpha `254` pixels and is not registered with `"fixed_color": true`, MCA treats it as an old-style eye texture. The legacy system guesses the sclera, iris, and details from the painted colors.

That compatibility path is useful for existing packs, but the guess can be ambiguous. New tintable eyes should use the explicit alpha `254` mask instead.

# Common mistakes

* Use alpha `254` only for pixels MCA should recolor.
* Use exactly one RGB channel on each alpha `254` pixel.
* Leave ordinary fixed pixels at normal alpha `255`.
* Do not create separate eye PNGs just for different eye colors; MCA supplies the color at runtime.
* Use `"fixed_color": true` only when the entire eye should ignore villager eye colors.
* Use `"replace": false` unless you intentionally want to replace the existing eye list.

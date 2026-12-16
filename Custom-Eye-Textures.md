[← Custom Skin Textures](https://github.com/Luke100000/minecraft-comes-alive/wiki/Custom-Skin-Textures)

- To repaint a built-in eye, put your PNG at the original path in a resource pack. For example, `assets/mca/skins/face/normal/0.png` replaces style `0` without a datapack.
- To [add a style to the picker](#add-an-eye), put the PNG in a resource pack and register it in a datapack.
- To give a villager two eye colors, use [tintable irises](#paint-the-eye) and enable Heterochromia in the editor. You can choose each color separately with one PNG.
- To change the artwork when Heterochromia is active, add an [optional `_hetero.png`](#artwork-for-heterochromia) beside the original PNG.

## Artwork for Heterochromia

The optional `_hetero.png` file works from these MCA Reborn releases onward:

| Minecraft | First MCA Reborn release with alternate artwork |
| --- | --- |
| 1.21.1 | [7.8.2](https://github.com/Luke100000/minecraft-comes-alive/releases/tag/7.8.2%2B1.21.1) |
| 26.1.2 | [8.2.2](https://github.com/Luke100000/minecraft-comes-alive/releases/tag/8.2.2%2B26.1.2) |
| 26.2 | [8.2.2](https://github.com/Luke100000/minecraft-comes-alive/releases/tag/8.2.2%2B26.2) |
| 26.3 | [8.2.2](https://github.com/Luke100000/minecraft-comes-alive/releases/tag/8.2.2%2B26.3) |

Add one PNG to your resource pack to give characters with Heterochromia one amber eye and one blue eye.

1. Copy the full eye texture from `assets/mca/skins/face/normal/0.png`, including the whites and outlines. Save the copy in the same folder as `0_hetero.png`.
2. On the 64×64 image, paint pixels (10, 13) and (10, 14) amber, and (13, 13) and (13, 14) blue. Count from 0 at the top left. Set alpha to `255` on those four pixels to keep the colors you painted.
3. Leave `0_hetero.png` out of the datapack. Press `F3 + T` to reload your resource pack, then toggle Heterochromia in the villager editor with the original style selected.

With Heterochromia on, face the villager. You’ll see amber on your left (the villager’s right eye) and blue on your right (the villager’s left eye). If you turn the trait off or remove the alternate file, you’ll see the original artwork.

For another eye style, insert `_hetero` before `.png` and keep the same namespace and folder.

| Existing eye style | Optional file in the resource pack |
| --- | --- |
| `mca:skins/face/normal/0.png` | `assets/mca/skins/face/normal/0_hetero.png` |
| `example:skins/face/normal/my_eye.png` | `assets/example/skins/face/normal/my_eye_hetero.png` |

## Add an eye

1. [Download the 64×64 template](images/custom-eye-template.png) or copy an existing eye. Save it as `my_eye.png`.
2. Put the PNG in your resource pack and create the JSON file in your datapack. Replace `example` in both paths and in the JSON with your pack’s namespace.

   | Pack | Path |
   | --- | --- |
   | Resource pack | `assets/example/skins/face/normal/my_eye.png` |
   | Datapack | `data/example/skins/eyes/normal.json` |

3. Paste this into `normal.json`. The ID uses the namespace followed by `:` and the path starting at `skins/face/`. Keep the `.png` extension and omit `assets/example/`:

   ```json
   {
     "replace": false,
     "textures": [
       "example:skins/face/normal/my_eye.png"
     ]
   }
   ```

4. Enable both packs. Run `/reload` with operator permissions or restart the server to load the JSON. Press `F3 + T` in Minecraft to reload the PNG.
5. Check the eye in the villager editor. Once it appears, you can edit the PNG and press `F3 + T` to see each change.

In multiplayer, the server sends players the list of eyes when they join and after a successful datapack reload. Each player still needs the matching base textures. A modpack can include both packs.

## Paint the eye

Use a 64×64 RGBA PNG. Alpha is the fourth number in each pixel’s RGBA value.

- **Fixed colors:** Paint at alpha `255`. Use this for the whites of the eyes, pupils, lashes and outlines. For a fully fixed eye, leave out alpha `254` entirely. No extra setting is needed.
- **Villager eye color:** Set alpha to exactly `254` on the pixels you want MCA to recolor. Use exactly one nonzero RGB channel, as shown below.
- **Transparent areas:** Use alpha `0` for the background. Other values from `1` to `253` give ordinary partial transparency.

![Enlarged eye texture with green pixels marking the iris](images/custom-eye-mask-example.png)

### Shade the iris

For each pixel at alpha `254`, pick one RGB channel and leave the other two at zero. Red marks a shadow, green marks the main color and blue marks a highlight. These are instructions for MCA, so a green pixel can turn brown in the game.

| What you want | RGBA |
| --- | --- |
| Fixed off-white | `254, 251, 249, 255` |
| Shadow | `255, 0, 0, 254` |
| Main color | `0, 255, 0, 254` |
| Highlight | `0, 0, 255, 254` |
| Darker main color (about half strength) | `0, 128, 0, 254` |
| Transparent background | `0, 0, 0, 0` |

Set the channel to `255` for the full tone or lower it toward `1` to darken it. Keep alpha at `254`. If a shadow looks too dark, try `0, 217, 0, 254` for a slightly darker shade of the main color. Raise `217` toward `255` to reduce the contrast.

![The red, green and blue markers beside the finished blue eye](images/custom-eye-three-tone-example.png)

MCA normally uses the villager’s natural or selected eye color, then makes a darker shadow and a lighter highlight. **Iris Brightness** adjusts all three tones, including custom tones. It doesn’t change fixed pixels. World lighting can still affect how bright the eyes look.

![The same PNG on villagers with blue, green and brown eyes](images/custom-eye-color-examples.png)

## Choose who gets the eye

Use `normal.json` for neutral eyes. For a gender-specific list, use `data/example/skins/eyes/male.json` or `data/example/skins/eyes/female.json`. For example, this goes in `female.json`:

```json
{
  "replace": false,
  "textures": [
    "example:skins/face/normal/female/my_eye.png"
  ]
}
```

The filename sets the default category. To override it for one eye or change how often that eye appears, put an object like this inside the `textures` list in place of the ID string:

```json
{
  "id": "example:skins/face/normal/my_eye.png",
  "gender": "neutral",
  "chance": 0.5
}
```

- `gender` accepts `female`, `male` or `neutral`.
- `chance` is a relative weight. An eye with `0.5` is half as likely to be picked as an eligible eye with the default weight of `1.0`. A value of `0` resets the weight to `1.0`; it doesn’t disable the eye.

MCA uses these categories for random selection and editor filters. You can still pick a different category manually. Children inherit a style from one parent, but the server can substitute a compatible style if the inherited one isn’t available for that child. Natural eye color and brightness are inherited separately.

When you open an older 1.21.1 world, MCA converts the old face gene (`GeneFace`) into an eye style and sets up eye-color genetics. You don’t need to edit villager saves.

## Optional: customize the shading for one color

To pick three tones for an exact eye color, add `tone_overrides` to the eye’s datapack entry. This example changes the shading of tintable pixels only when the input color is `#53351d`:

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

Use `#RRGGBB` for every color and include all three fields: `shadow`, `primary` and `highlight`. Other colors keep MCA’s automatic shading. Iris Brightness still applies. The alternate uses the original style’s tone overrides.

## Optional: replace a built-in list

Leave `"replace": false` when adding eyes. Setting it to `true` replaces earlier entries at the same namespace and file path.

For example, to clear MCA’s neutral list while keeping its male and female lists, put this in `data/mca/skins/eyes/normal.json`:

```json
{
  "replace": true,
  "textures": []
}
```

The server controls which eyes are available and which are disabled. Removing an eye can change the style saved on villagers who used it. If disabling styles leaves a gender without a natural choice, MCA can keep a compatible style from the list. If it can’t find one, it uses `mca:skins/face/normal/0.png`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| My eye isn’t in the picker. | Select **All styles**. Check that the server has enabled the datapack and that the eye ID isn’t in `disabledEyeTextures`. Run `/reload` after editing the JSON. |
| The eye is listed but the texture is missing. | Check that the part before `:` matches the folder under `assets/` and that the rest matches the PNG path, including `.png`. Reload with `F3 + T`. |
| The iris stays green or doesn’t change color. | Reopen the eye texture from your resource pack. Check that alpha is exactly `254` and only one RGB channel is above zero. MCA leaves pixels with mixed channels as painted. |
| The two iris colors look swapped. | Left and right refer to the villager. MCA splits the visible artwork down the middle, so check for stray pixels on either side. |
| My artwork changes color unexpectedly. | Check the alpha value on those pixels. Use `255` for solid colors you want to keep. |

### Why do I still see the original eyes?

- Check that the character has Heterochromia and uses the matching style. The alternate only changes open eyes. Blinking, sleep and death still take priority. Closed Eyes stays closed.
- Keep the original style in the server’s eye list and its PNG available on the client. An alternate can’t replace a missing style or its fallback. MCA skips an alternate registered as another style and never adds `_hetero` twice.
- Open the alternate in an image editor. MCA uses the original if the PNG is unreadable, fully transparent or the wrong size. Use a square 64×64 image or an integer multiple with the same layout.
- Check your pack order. Minecraft picks the highest-priority file for each path separately. If the highest-priority alternate is broken, MCA uses the original even if a lower pack has a working alternate.

Players without the alternate still see separate iris colors on tintable pixels. To switch back, remove the alternate and press `F3 + T`.

### Why does everyone have the painted eyes?

Check whether you edited `0.png` instead of `0_hetero.png`. Replacing `0.png` changes the eye for every character using that style on your client.

### Why isn’t the alternate in the picker?

It’s part of the original style. Switching artwork keeps the saved style and height offset. The editor uses the visible artwork to limit how far you can move the eyes.

### Why do Rainbow Eyes look different in a skin export?

You can mix fixed and tintable pixels in the same image. Dye, Iris Brightness and Rainbow Eyes leave fixed pixels alone. Rainbow Eyes cycles the color of tintable pixels in game. With Heterochromia, the two eyes are half a cycle apart.

The live face, editor, baked player face and exported skin all use the same eye artwork. An exported PNG captures one moment in the cycle. If you enable `bakePlayerFace` for your own MCA villager model, your baked face uses your natural or selected eye colors instead. Other players’ faces still animate. Neither a baked face nor an export captures a blink.

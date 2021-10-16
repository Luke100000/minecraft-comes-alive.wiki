# New Skin System
MCA 7.0+ uses a new, layer-based skin system that allows combinations and genetics to work. Since the actual naked skin texture, as well as faces, are too hardcoded, you can only extend clothes and hairs.

# Clothing
Adding clothes is easy. Inside your resource pack, make sure following file exist:

`assets/[yourNamespace]/skins/clothing/[type]/[gender]/[profession]/[nr].png`
* `yourNamespace` is your pack id
* `type` is either `normal` or `zombie`. I suggest using [my tools](https://github.com/Luke100000/minecraft-comes-alive/wiki/Tools) to automatically create zombified versions of your clothes.
* `gender` is either `male`, `female` or `neutral` if the clothes should be worn by both genders.
* `profession` is the profession without namespace, e.g. `armorer`
* `nr` is the number, starting by 0 (!), no skipping.

Skins are 64px by 64px Alex format files, only the clothes. The second layer is supported.

And inside your datapack:

`data/[yourNamespace]/skins/clothing/[gender].json`

The `.json` file contains a map of your skins, make sure the values match the textures available.
Each profession (with namespace this time) has a map with the `count` of available skins (be careful, skins start with 0, common mistake) and an optional `chance` (can be used when a bunch of similar skins is imported to prevent flooding the existing pool).

For example:
```json
{
  "minecraft:none": { "count": 1, "chance": 0.15 },
  "minecraft:armorer": { "count": 5 },
  "minecraft:butcher": { "count": 5 },
  "minecraft:cartographer": { "count": 5 },
  "minecraft:cleric": { "count": 5 },
  "minecraft:farmer": { "count": 5 },
  "minecraft:fisherman": { "count": 5 },
  "minecraft:fletcher": { "count": 5 },
  "minecraft:leatherworker": { "count": 5 },
  "minecraft:librarian": { "count": 6 },
  "minecraft:mason": { "count": 5 },
  "minecraft:nitwit": { "count": 1 },
  "minecraft:shepherd": { "count": 5 },
  "minecraft:toolsmith": { "count": 5 },
  "minecraft:weaponsmith": { "count": 5 },

  "mca:baker": { "count": 5 },
  "mca:miner": { "count": 5 },
  "mca:archer": { "count": 5 },
  "mca:guard": { "count": 5 },
  "mca:child": { "count": 10 }
}

```

# Clothing
Hair is similar. Inside your resource pack, make sure following files exist:

`assets/[yourNamespace]/skins/hair/[gender]/[nr].png`

`assets/[yourNamespace]/skins/hair/[gender]/[nr]_overlay.png`

Hair is also a 64px by 64px file, the second layer is also supported. However, since hair color is multiplied onto it at runtime, hair should be black and white. The brightest part should be white, the darkest part gray (since black would always result in pitch black no matter the hair color).

Optionally you can create a `[nr]_overlay.png` texture. This texture is drawn above the hair, without any hair color applied. Should be used for any accessories.

And inside your datapack:

`data/[yourNamespace]/skins/hair/[gender].json`

For example:
```json
{
    "count": 15,
    "chance": 1.0
}
```
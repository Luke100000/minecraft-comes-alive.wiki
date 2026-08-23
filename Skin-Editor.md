# Skin Editor and Library

MCA includes an in-game editor and online library for creating, previewing, sharing, and using custom clothing and hairstyles.

It is **not intended for complete player skins**. Clothing uploads should contain clothing only, and hairstyle uploads should contain hair only.

If you are making a normal resource pack instead of publishing through the library, see [Custom Clothing](https://github.com/Luke100000/minecraft-comes-alive/wiki/Custom-Clothing) and [Custom Hairstyles](https://github.com/Luke100000/minecraft-comes-alive/wiki/Custom-Hairstyles).

Custom eye textures are not uploaded through the clothing and hairstyle library. A custom eye uses server-side catalog JSON plus a matching client PNG, like MCA's other server-authoritative appearance entries. See [Custom Eye Textures](https://github.com/Luke100000/minecraft-comes-alive/wiki/Custom-Eye-Textures).

## Library rules

The public library is shared by everyone, so uploaded textures should be usable as MCA clothing or hair and should follow the rules below. You can report a library entry from its details menu if it breaks these rules.

### 1. Upload a usable texture

The upload should clearly be a piece of clothing or a hairstyle and should work as that layer in game.

Examples of invalid uploads include:

* random lines or test images
* a complete player skin uploaded as clothing
* a hairstyle that still contains the face or skin
* obvious texture errors that make the asset unusable

### 2. Keep uploads appropriate

Do not upload content that is illegal or clearly inappropriate for the public library.

* Offensive Content: Skins that promote hate speech, racism, sexism, or any form of discrimination.
* Violence or Gore: Skins that contain excessively violent or gory imagery.
* Explicit Adult Content: Skins that feature explicit sexual or pornographic material.
* impersonation or endorsement of public figures in political or otherwise inappropriate contexts
* content that would be illegal to distribute

### 3. Respect copyright

Only upload assets you created or have permission to share. If a license requires attribution, include the artist's name in the asset title or description.

### Invalid textures

The library can hide textures that look like full skins instead of clothing or hairstyles, but automatic detection is not perfect. Report an entry as an invalid texture if it cannot be used correctly as its listed type.

## Create clothing

Drag and drop premade clothing or a vanilla skin into the editor. Legacy 32px skins and slim-format skins can be converted by the editor.

Remove everything except the clothing. The final texture should contain **no face, no skin, and no hair**. Add useful metadata such as the name, profession, and tags before publishing.

The source skin on the left should be cleaned down to clothing only, like the texture on the right:
![clothing](https://github.com/Luke100000/minecraft-comes-alive/assets/7905977/1af6c02a-f932-4391-a970-e4fc4ef847ed)

## Create a hairstyle

Hair is tinted by MCA at runtime, so the final hairstyle should normally be grayscale and fairly bright.

Remove everything except the hair, convert it to grayscale, then adjust the brightness and contrast. Avoid making the whole texture black because black pixels stay black when MCA applies the villager's hair color.

The source skin on the left is cleaned to hair in the center, then converted to a bright grayscale texture on the right:
![hair](https://github.com/Luke100000/minecraft-comes-alive/assets/7905977/94dc7364-0181-470f-85bc-c028f9240da0)

## Editor controls

* Left click sets a pixel.
* Right click removes a pixel.
* Middle click or `P` picks a color.
* `F` fill-deletes a region. The slider in the lower-right controls the tolerance.
* `Z` or `Y` undoes a step.
* Hold middle mouse or Space to pan.
* Use the mouse wheel to zoom.

## Signing in

You can browse and use public library assets without signing in. Publishing, liking, and other account actions require authentication so uploads and personal collections can be associated with an account.

## Contact
For copyright or account-related issues: conczin@gmail.com

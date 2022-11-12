> **Important: as of november 2022, this wiki is deprecated**. All new info will be published at my new website:
>
> [daenvil.github.io/MCDatapacks/vegancraft.html](https://daenvil.github.io/MCDatapacks/vegancraft.html)
>
> This wiki may contain outdated info and it will be removed after some months have passed since the transition.

***

<img src="https://github.com/daenvil/vegancraft/blob/v1d/docs/assets/ethical_textiles/pack.png" alt="logo" align="right"/>

A datapack that adds plant-based alternatives to leather, string, and wool.

You will need my [Acacia Gum datapack](https://github.com/daenvil/vegancraft/wiki/Acacia-Gum/) in order to have a vegan leather option (but it's not required to use this datapack).

## Downloads
![Minecraft supported versions](https://img.shields.io/badge/supported%20MC%20versions-1.17%2B-green?style=flat-square)
![Tested versions](https://img.shields.io/badge/tested%20in-1.17.1%2C%201.18.2%2C%201.19.2-informational?style=flat-square)

- Latest Release (v1): [PlanetMinecraft](https://www.planetminecraft.com/data-pack/ethical-textiles-plant-string-and-leather/) | [Github](https://github.com/daenvil/vegancraft/releases/download/v1d/ethical_textiles_v1.zip)
- Required Resourcepack: [PlanetMinecraft](https://www.planetminecraft.com/data-pack/ethical-textiles-plant-string-and-leather/) | [Github](https://github.com/daenvil/vegancraft/releases/download/v1d/vegancraft-RP_v1d.zip)

## Features

### New recipes

> These recipes will output a knowledge book, the knowledge book will convert automatically into the desired item once you click on it. ***Not compatible with recipe unlockers***.

#### Faux Leather

Crafted with 3 slime balls and either 3 of the following ingredients:
- Cactus
- Dark oak log or wood

or 6:
- Bamboo
- Paper
- Dried kelp.

<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1d/docs/assets/ethical_textiles/screenshots/recipes/leather.gif" alt="Faux leather recipes" align="center" width=300 height=auto/>
</p>

#### Rudimentary beds
**Beds** can be crafted with 3 wooden planks and 3 hay, or 6 jungle leaves or grass.

<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1d/docs/assets/ethical_textiles/screenshots/recipes/bed.gif" alt="Rudimentary bed recipes" align="center" width=300 height=auto/>
</p>

#### Plant-based string
Vines, sugar cane, and dripleaves can be used to craft **string**. Use 4 of these strings to craft vegan "wool".

<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1d/docs/assets/ethical_textiles/screenshots/recipes/string.gif" alt="Plant string recipes" align="center" width=200 height=auto/>
</p>

#### Synthetic cobwebs
**Cobwebs** can be crafted with 8 strings and a slime ball.

### Custom textures
Faux leather and plant string have their own texture. Here they are compared to their vanilla counterparts:
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1d/docs/assets/ethical_textiles/screenshots/texture_comparison.png" alt="Texture comparison" align="center" width=120 height=auto/>
</p>

The [Vegancraft Resourcepack](#downloads) is required to see this texture in-game.

> *Warning: due to the way I coded the recipes, sometimes the output will show the actual vanilla item instead of the knowledge book. If you want the custom item name and texture, just change the position of any ingredient and the output will change to the knowledge book. I decided to do it this way so the recipes show up in the in-game recipe book, instead of having to memorize them.*
> - *Here is an example, the recipe shows a vanilla bed, and changing the position of one ingredient outputs the knowledge book:*
> <p align="center">
>   <img src="https://github.com/daenvil/vegancraft/blob/v1d/docs/assets/ethical_textiles/screenshots/swap_ingredients.gif" alt="Swapping the position of two ingredients will change the output to a knowledge book, if it was not already" align="center" width=300 height=auto/>
> </p>

### Vegancraft

This is a standalone datapack, but was designed as a part of [Vegancraft](https://github.com/daenvil/vegancraft/wiki), a collection of datapacks with the goal of making a vegan gamestyle possible in a vanilla-like way without missing any game features.

As part of its integration on Vegancraft, this datapack includes the following additional features:

- A custom advancement tree.
- Some xp will be awarded when crafting faux leather and plant string. For leather, the amount of xp is equivalent to that you would get by getting it the "regular" way (breeding and killing cows). For string, it is only 0.1 XP, since it's very easy to get.
- Vegan ingredients detection: the datapack will try to determine if you are using vegan ingredients or not when crafting these items, labelling them if they are not vegan. Vegan and non-vegan items do not stack.
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1d/docs/assets/ethical_textiles/screenshots/slime_leather.png" alt="Faux leather with animal slime" align="center" width=200 height=auto/>
</p>

If, for any reason, you want to remove these features, you can use the command "**/function dnv.vegancraft:toggle**" to disable them. You can also use that command to turn them on again.

### Future features

In the future, I might consider:

- Improving the existing recipes and advancements.
- Adding a recipe for plant-based "feathers", it would likely involve strings and paper or leaves, so it would fit within this datapack.
- Improving the vegan advancement tree.

## Reasoning for the recipes

- Faux leather is based on real-world alternatives for leather, dark oak representing tree bark. Slime represents the plastic substances which are often used in their manufacture.
- Rudimentary beds: I just found it weird how in the early game you need to find sheep in order to sleep, and thought it would make sense to be able to craft beds with more rudimentary materials.
- String: since the most common real-world plants that produce fibers are not in the game (cotton, linen, flax...) I just decided to take the vanilla plants that looked more "stringy" and also sugar cane, because in-game it is already implied that it produces fiber since you make paper from it.
- Since cobweb is rarely used in the game, I just added a simple recipe which represents strings covered in slime to make them sticky.
- I considered adding a recipe for rabbit hides but, since they are only used to craft bundles, which are not yet officially in the game, I didn't do it. If you want to craft bundles without killing rabbits, I suggest using [Vanilla Tweaks' Craftable Bundles (Leather)](https://vanillatweaks.net/picker/crafting-tweaks/).
- I didn't create a "vegan wool" item because of how many color variants there are and the difficult/cumbersome it would be to have a vegan variant for each one of them.

## Known issues and solutions
- As mentioned before, some recipes in the in-game recipe book will show the vanilla item instead of the custom one. This is on purpose since it is the only way (to my knowledge) of making them appear on the recipe book. The recipes of the custom items are shapeless, so you can just change the position of any ingredient and the output will change to the knowledge book, which will convert to the custom item. You can also use this to your advantage if you already have vanilla items in your inventory and you want to stack on them instead of having custom items on a separate stack. However, this is not consistent and sometimes the knowledge book is the only possible output.
- Vegan ingredients detection can fail if you drop or pick up vegan items while having the crafting table UI open. This will not be fixed as it is a very rare occurrence and easily avoidable, and the solution would be very difficult to code with datapack functionalities, if not impossible.

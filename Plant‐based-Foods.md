> **Important: as of november 2022, this wiki is deprecated**. All new info will be published at my new website:
>
> [daenvil.github.io/MCDatapacks/vegancraft.html](https://daenvil.github.io/MCDatapacks/vegancraft.html)
>
> This wiki may contain outdated info and it will be removed after some months have passed since the transition.

***

<img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/pack.png" alt="logo" align="right"/>

A datapack that adds vegan alternatives to dairy, eggs, honey, and meat.

## Downloads
![Minecraft supported versions](https://img.shields.io/badge/supported%20MC%20versions-1.16.2%2B-green?style=flat-square)
![Tested versions](https://img.shields.io/badge/tested%20in-1.16.5%2C%201.17.1%2C%201.18.2%2C%201.19.2-informational?style=flat-square)

- Latest Release (v1.0.1): [PlanetMinecraft](https://www.planetminecraft.com/data-pack/plant-based-foods/) | [Github](https://github.com/daenvil/vegancraft/releases/download/v1c/plant-based_foods_v1.0.1.zip)
- Required Resourcepack: [PlanetMinecraft](https://www.planetminecraft.com/data-pack/plant-based-foods/) | [Github](https://github.com/daenvil/vegancraft/releases/download/v1d/vegancraft-RP_v1d.zip)

## Features

- _[Link to Youtube video showcasing all the features of this datapack](https://youtu.be/0FibGt2cS10)_

### New recipes

> These recipes will output a knowledge book, the knowledge book will convert automatically into the desired item once you click on it. ***Not compatible with recipe unlockers***.

#### Plant-based milk
Crafted with a water bucket, an empty bucket, and 6 wheat seeds, pumpkin seeds, potatoes, or sunflowers. *Behaves as a milk bucket*.
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/milk2.png" alt="Plant milk recipe" align="center" width=300 height=auto/>
</p>

#### Egg baking alternatives
**Pumpkin pies** and **cakes** can be crafted by replacing the egg in the vanilla recipe with wheat or a potato.
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/pie.png" alt="Pumpkin pie recipe" align="center" width=300 height=auto/>
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/cake.png" alt="Cake recipe" align="center" width=300 height=auto/>
</p>

#### Vegan honey
Crafted in two ways:
- A water bucket, an empty bottle, and 6 flowers.
- An empty bottle and 4 apples.

*Behaves as a honey bottle*.

<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/flower_honey.png" alt="Flower honey recipe" align="center" width=300 height=auto/>
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/apple_honey.png" alt="Apple honey recipe" align="center" width=300 height=auto/>
</p>

#### Seitan steak
Crafted with a water bucket, 3 wheat, and either mushroom stew or beetroot soup. *Behaves as a steak*.
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/seitan.png" alt="Seitan steak recipe" align="center" width=300 height=auto/>
</p>
Alternatively, use hay bales instead of wheat to produce seitan more efficiently:
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/seitan2.png" alt="Seitan steak recipe with hay bale instead of wheat" align="center" width=300 height=auto/>
</p>


#### Not-fish fillet
Crafted with a (seitan) steak and 3 kelp. *Behaves as raw cod (so you can attract cats with it and tame them)*.
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/recipes/fillet.png" alt="Not-fish fillet recipe" align="center" width=300 height=auto/>
</p>

### Custom textures
Each of the new food items has its own texture. Here they are compared to their vanilla counterparts:
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/texture_comparison.png" alt="Texture comparison" align="center" width=240 height=auto/>
</p>

The [Vegancraft Resourcepack](#downloads) is required to see these textures in-game.

> *Warning: due to the way I coded the recipes, sometimes the output will show the actual vanilla item instead of the knowledge book. If you want the custom item name and texture, just change the position of any ingredient and the output will change to the knowledge book. I decided to do it this way so the recipes show up in the in-game recipe book, instead of having to memorize them.*
> - *Here is an example, the recipe shows a vanilla honey bottle, and changing the position of one ingredient outputs the knowledge book:*
> <p align="center">
>   <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/swap_ingredients.gif" alt="Swapping the position of two ingredients will change the output to a knowledge book, if it was not already" align="center" width=300 height=auto/>
> </p>

### Vegancraft

This is a standalone datapack, but was designed as a part of [Vegancraft](https://github.com/daenvil/vegancraft/wiki), a collection of datapacks with the goal of making a vegan gamestyle possible in a vanilla-like way without missing any game features.

As part of its integration on Vegancraft, this datapack includes the following additional features:

- A custom advancement tree.
- Vegan ingredients detection: since you can craft cakes with cow milk and not-fish fillets with cow meat, the datapack will try to determine if you are using vegan ingredients or not when crafting these items, labelling them if they are not vegan. Vegan and non-vegan items do not stack.
<p align="center">
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/milk_cake.png" alt="Egg-free cake with milk" align="center" width=200 height=auto/>
  <img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/vegan_food/screenshots/meat_fillet.png" alt="Not-fish fillet with meat" align="center" width=200 height=auto/>
</p>

- Cats and wolves tamed with vegan food will have a green collar by default, instead of the usual red (check out my *[Omnivorous Pets](https://github.com/daenvil/vegancraft/wiki/Omnivorous-Pets)* datapack if you want to tame wolves and cats with more kinds of foods).

If, for any reason, you want to remove these features, you can use the command "**/function dnv.vegancraft:toggle**" to disable them. You can also use that command to turn them on again.

## Reasoning for the recipes

- All of the plant milk recipes are based on real plant-based milks (the sunflower representing sunflower seeds).
- The egg replacements -wheat and potato- represent wheat flour and potato starch, respectively, both used in real-life egg-free baking.
- Flower honey represents a kind of vegan honey that can be made by boiling flowers in water. Apple honey represents apple syrup, as there are also recipes for vegan honey made from apple syrup or juice.
- Seitan is made by soaking wheat flour in water and filtering it. The stew/soup represents a marinade to give the seitan steak flavour.
- Not-fish fillet is based on real recipes for "vegan fish", although in real life it is more common to use tofu for this.

## Known issues and solutions
- As mentioned before, some recipes in the in-game recipe book will show the vanilla item instead of the custom one. This is on purpose since it is the only way (to my knowledge) of making them appear on the recipe book. The recipes of the custom items are shapeless, so you can just change the position of any ingredient and the output will change to the knowledge book, which will convert to the custom item. You can also use this to your advantage if you already have vanilla items in your inventory and you want to stack on them instead of having custom items on a separate stack. However, this is not consistent and sometimes the knowledge book is the only possible output.
- Vegan ingredients detection can fail if you drop or pick up vegan items while having the crafting table UI open. This will not be fixed as it is a very rare occurrence and easily avoidable, and the solution would be very difficult to code with datapack functionalities, if not impossible.

## Notes for developers
If you are creating a datapack that adds custom food and you want your custom food to be recognized by this datapack, just do the following:
- If it is a vegan food retexturing a non-vegan food item, just include the tag "dnv.Vegan:1b" in the NBT tags of the item.
- If it is a non-vegan food retexturing a vegan food item, just include the tag "dnv.Vegan:0b" in the NBT tags of the item.

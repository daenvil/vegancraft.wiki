> **Important: as of november 2022, this wiki is deprecated**. All new info will be published at my new website:
>
> [daenvil.github.io/MCDatapacks/vegancraft.html](https://daenvil.github.io/MCDatapacks/vegancraft.html)
>
> This wiki may contain outdated info and it will be removed after some months have passed since the transition.

***

<img src="https://github.com/daenvil/vegancraft/blob/v1c/docs/assets/omni_pets/pack.png" align="right"/>

A datapack that allows you to tame wolves and cats using any food.

## Downloads

### 1.19+ version
![Minecraft supported versions](https://img.shields.io/badge/supported%20MC%20versions-1.19%2B-green?style=flat-square)
![Tested versions](https://img.shields.io/badge/tested%20in-1.19-informational?style=flat-square)

- Latest release (v1): [PlanetMinecraft](https://www.planetminecraft.com/data-pack/omnivorous-pets/) | [Github](https://github.com/daenvil/vegancraft/releases/download/v1b/omnivorous_pets_v1.zip)

### 1.16.2-1.18.2 version
![Minecraft supported versions](https://img.shields.io/badge/supported%20MC%20versions-1.16.2--1.18.2-green?style=flat-square)
![Tested versions](https://img.shields.io/badge/tested%20in-1.16.5%2C%201.17.1%2C%201.18.2-informational?style=flat-square)

- Latest release (v1-mc1.16.2-1.18.2): [PlanetMinecraft](https://www.planetminecraft.com/data-pack/omnivorous-pets/) | [Github](https://github.com/daenvil/vegancraft/releases/download/v1b-mc1.16.2-1.18.2/omnivorous_pets_v1-mc1.16.2-1.18.2.zip)

### Installation

- Drop the datapack zip file inside the "datapacks" folder of your world folder (*\<your minecraft folder\>/saves/\<your world\>/datapacks/*).

## Features

- _[Link to Youtube video showcasing all the features of this datapack](https://youtu.be/V5IjyHmo3BI)_

### Taming

Throw food at stray cats or wolves to attempt to tame them. They will eat any food thrown by players if they are close enough to it.
- Wolves will react the same way as if you just gave them a bone (1/3 chance of being tamed).
- Cats are picky eaters, so food consumed this way will only have a 20% chance of taming them.

<p align="center">
  <img src="https://raw.githubusercontent.com/daenvil/vegancraft/v1c/docs/assets/omni_pets/screenshots/example.gif" alt="Example of taming a wolf by throwing food at them" align="center" width=300 height=auto/>
</p>

#### Accepted foods

Basically any food that can be eaten by you -except chocolate cookies- and some others which make sense for animals to eat, like sugar cane and mushrooms. Here's the full list as it is in the code:

<details>
    <summary>List of accepted foods (item ids)</summary>
  
    "minecraft:sugar",
    "minecraft:spider_eye",
    "minecraft:fermented_spider_eye",
    "minecraft:dried_kelp",
    "minecraft:glow_berries",
    "minecraft:sweet_berries",
    "minecraft:egg",
    "minecraft:turtle_egg",
    "minecraft:melon_slice",
    "minecraft:sugar_cane",
    "minecraft:cooked_chicken",
    "minecraft:cooked_cod",
    "minecraft:cooked_mutton",
    "minecraft:cooked_porkchop",
    "minecraft:cooked_rabbit",
    "minecraft:cooked_salmon",
    "minecraft:pufferfish",
    "minecraft:beef",
    "minecraft:chicken",
    "minecraft:cod",
    "minecraft:mutton",
    "minecraft:porkchop",
    "minecraft:rabbit",
    "minecraft:rabbit_foot",
    "minecraft:salmon",
    "minecraft:cooked_beef",
    "minecraft:tropical_fish",
    "minecraft:apple",
    "minecraft:beetroot",
    "minecraft:carrot",
    "minecraft:melon",
    "minecraft:red_mushroom",
    "minecraft:brown_mushroom",
    "minecraft:potato",
    "minecraft:pumpkin",
    "minecraft:wheat",
    "minecraft:baked_potato",
    "minecraft:bread",
    "minecraft:beetroot_soup",
    "minecraft:mushroom_stew",
    "minecraft:rabbit_stew",
    "minecraft:suspicious_stew",
    "minecraft:cake",
    "minecraft:pumpkin_pie",
    "minecraft:bone",
    "minecraft:rotten_flesh"
</details>

### Vegancraft
This is a standalone datapack, but was originally designed as a part of Vegancraft, a collection of datapacks with the goal of making a vegan gamestyle possible in a vanilla-like way without missing any game features. Check out my **[Plant-based Foods](https://www.planetminecraft.com/data-pack/plant-based-foods/)** datapack if you also want to be able to heal and breed your pets with plant-based food, and some additional features.

## Known issues and solutions

- Cats won't approach you as they do if you hold raw fish, so you will have to catch them somehow or run behind them and throw the food at them (they have an increased "eating range" compared to wolves so that this is not impossible). You can also just throw a lot of food in the ground around them and they will eat it when walking over it. Easiest way is to first leash them so they stop running, and then try to tame them.
- Stray cats and wolves will eat any valid food which was thrown by a player and which is within their "eating range" (1 block for wolves, 2.5 blocks for cats), so it can happen that you feed them by accident.

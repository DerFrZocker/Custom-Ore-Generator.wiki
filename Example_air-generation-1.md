# Air Generation 1 by Lothari
<br>
This Example while generated large air cavities, which generates a nice looking cave biome.

## Images:

<img src="https://i.imgur.com/4GYK4ap.png" width="500" height="300">
<img src="https://i.imgur.com/ZKFkrDX.jpg" width="500" height="300">

## Code:

    - ==: CustomOreGenerator#OreConfig
    name: air-generation-1
    material: AIR
    ore-generator: VANILLA_MINABLE_GENERATOR   
    block-selector: COUNT_RANGE
    activated: true
    generated-all: true
    replace-materials:
    - LAPIS_ORE
    - DIRT
    - STONE
    - DIAMOND_ORE
    - ANDESITE
    - EMERALD_ORE
    - COBBLESTONE
    - DIORITE
    - OAK_PLANKS
    - ORANGE_GLAZED_TERRACOTTA
    - REDSTONE_ORE
    - WATER
    - COAL_ORE
    - IRON_ORE
    - LAVA
    - GOLD_ORE
    - OAK_FENCE
    - MOSSY_COBBLESTONE
    - GRAVEL
    - GRANITE
    ore-settings:
      VEINS_PER_CHUNK: 1
      MINIMUM_HEIGHT: 26
      HEIGHT_RANGE: 20
      VEIN_SIZE: 158
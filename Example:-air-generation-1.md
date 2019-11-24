# Air Generation 1 by Lothari
<br>
This Example while generated large air cavities, which generates a nice looking cave biome.

## Images:

<img src="https://i.imgur.com/4GYK4ap.png" width="500" height="300">
<img src="https://i.imgur.com/ZKFkrDX.jpg" width="500" height="300">

## Code:

    value:
      ==: CustomOreGenerator#OreConfig
      name: air-generation-1
      material: AIR
      ore-generator: VANILLA_MINABLE_GENERATOR
      block-selector: COUNT_RANGE
      activated: true
      generated-all: true
      replace-materials:
      - DIRT
      - STONE
      - MOSSY_COBBLESTONE
      - GOLD_ORE
      - ANDESITE
      - GRAVEL
      - COBBLESTONE
      - DIAMOND_ORE
      - LAVA
      - LAPIS_ORE
      - GRANITE
      - EMERALD_ORE
      - WATER
      - IRON_ORE
      - COAL_ORE
      - DIORITE
      - REDSTONE_ORE
      - OAK_FENCE
      - OAK_PLANKS
      - ORANGE_GLAZED_TERRACOTTA
      ore-settings:
        VEINS_PER_CHUNK: 1
        MINIMUM_HEIGHT: 26
        HEIGHT_RANGE: 20
        VEIN_SIZE: 150
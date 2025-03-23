# Only edit this file if you 10000% sure you know what you are doing. 
# You can set everything via the plugin commands, no need to edit this file manully.

value:
  ==: CustomOreGenerator#OreConfig
  name: mythril
  material: NOTE_BLOCK
  ore-generator: VANILLA_MINABLE_GENERATOR
  block-selector: COUNT_RANGE
  activated: true
  generated-all: false
  biomes:
  - MEADOW
  - SNOWY_PLAINS
  - RIVER
  - SAVANNA_PLATEAU
  - WINDSWEPT_HILLS
  - FOREST
  - BADLANDS
  - BIRCH_FOREST
  - SNOWY_BEACH
  - SPARSE_JUNGLE
  - OLD_GROWTH_PINE_TAIGA
  - JAGGED_PEAKS
  - PLAINS
  - FROZEN_PEAKS
  - DESERT
  - JUNGLE
  - WINDSWEPT_FOREST
  - WOODED_BADLANDS
  - DARK_FOREST
  - TAIGA
  - FROZEN_OCEAN
  - FROZEN_RIVER
  - SNOWY_SLOPES
  - SWAMP
  - SNOWY_TAIGA
  - MANGROVE_SWAMP
  - DEEP_FROZEN_OCEAN
  - SAVANNA
  replace-materials:
  - STONE
  custom-data:
    ORAXEN: mythril_ore
  ore-generator-settings:
    ==: CustomOreGenerator#OreSettingsContainer
    ore-settings:
      VEIN_SIZE: 6.0
  block-selector-settings:
    ==: CustomOreGenerator#OreSettingsContainer
    ore-settings:
      MINIMUM_HEIGHT: -32.0
      VEINS_PER_CHUNK: 20.0
      HEIGHT_RANGE: 64.0

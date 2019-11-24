# How to create a custom ore

## Step 1: Create a new OreConfig

To create a Custom ore you must first create a new OreConfig, you can do this with the command `oregen create <name> <material> [<ore-generator>] [<block-selector>]`<br>
Variables:<br>
`name`: The name of the Ore config, the name can only contain the following characters a-z, A-Z, 0-9, - and _. The name is used as a seed parameter.<br>
`material`: The block which should be generated<br>
`ore-generator`: Which generator should be use, if not specific the `vanilla minable generator` is use.<br>
`block-selector`: Which block selector should be use, if not specific the `count range` block selector is use.
<br><br>
## Step 2: Set Replace material

After you create a new Ore Config you must set the material(s) on which your ore should get generated. This is typical the material that makes up the floor (Overworld: stone, End: end stone, Nether: netherrack). 
To set the replace material use the command: `/oregen set replace-material <ore-config> <material> ...`
<br><br>
## Step 3: Set values

Now you must set the settings of the ore config, this settings depends on which ore-generator and block-selector you selected. You can find a list of Settings [here](https://github.com/DerFrZocker/Custom-Ore-Generator/wiki/Settings).

To set this setting you can use the command `/oregen set value <ore-config> <setting> <value>`
<br><br>
## Step 4: Add the Ore config to a world

On the last step you must add the created ore-config to a world.
You can do this with the command: `/oregen add ore-config <world> <ore-config> [<position>]`
This step is super quick. Create the folder `atlases` at `src/main/resources/assets/minecraft/atlases` (you can see this in TEG's MMO too). Now, you need to create two files: `armor_trims.json` and `blocks.json`.

`armor_trims.json`:
<pre>{
  "sources": [
    {
      "type": "minecraft:paletted_permutations",
      "palette_key": "minecraft:trims/color_palettes/trim_palette",
      "permutations": {
        "amethyst": "minecraft:trims/color_palettes/amethyst",
        "copper": "minecraft:trims/color_palettes/copper",
        "diamond": "minecraft:trims/color_palettes/diamond",
        "diamond_darker": "minecraft:trims/color_palettes/diamond_darker",
        "emerald": "minecraft:trims/color_palettes/emerald",
        "gold": "minecraft:trims/color_palettes/gold",
        "gold_darker": "minecraft:trims/color_palettes/gold_darker",
        "iron": "minecraft:trims/color_palettes/iron",
        "iron_darker": "minecraft:trims/color_palettes/iron_darker",
        "lapis": "minecraft:trims/color_palettes/lapis",
        "netherite": "minecraft:trims/color_palettes/netherite",
        "netherite_darker": "minecraft:trims/color_palettes/netherite_darker",
        "quartz": "minecraft:trims/color_palettes/quartz",
        "redstone": "minecraft:trims/color_palettes/redstone",
        "resin": "minecraft:trims/color_palettes/resin",
        "examplematerial": "examplemod:trims/color_palettes/examplematerial"
      },
      "textures": [
        "minecraft:trims/entity/humanoid/sentry",
        "minecraft:trims/entity/humanoid_leggings/sentry",
        "minecraft:trims/entity/humanoid/dune",
        "minecraft:trims/entity/humanoid_leggings/dune",
        "minecraft:trims/entity/humanoid/coast",
        "minecraft:trims/entity/humanoid_leggings/coast",
        "minecraft:trims/entity/humanoid/wild",
        "minecraft:trims/entity/humanoid_leggings/wild",
        "minecraft:trims/entity/humanoid/ward",
        "minecraft:trims/entity/humanoid_leggings/ward",
        "minecraft:trims/entity/humanoid/eye",
        "minecraft:trims/entity/humanoid_leggings/eye",
        "minecraft:trims/entity/humanoid/vex",
        "minecraft:trims/entity/humanoid_leggings/vex",
        "minecraft:trims/entity/humanoid/tide",
        "minecraft:trims/entity/humanoid_leggings/tide",
        "minecraft:trims/entity/humanoid/snout",
        "minecraft:trims/entity/humanoid_leggings/snout",
        "minecraft:trims/entity/humanoid/rib",
        "minecraft:trims/entity/humanoid_leggings/rib",
        "minecraft:trims/entity/humanoid/spire",
        "minecraft:trims/entity/humanoid_leggings/spire",
        "minecraft:trims/entity/humanoid/wayfinder",
        "minecraft:trims/entity/humanoid_leggings/wayfinder",
        "minecraft:trims/entity/humanoid/shaper",
        "minecraft:trims/entity/humanoid_leggings/shaper",
        "minecraft:trims/entity/humanoid/silence",
        "minecraft:trims/entity/humanoid_leggings/silence",
        "minecraft:trims/entity/humanoid/raiser",
        "minecraft:trims/entity/humanoid_leggings/raiser",
        "minecraft:trims/entity/humanoid/host",
        "minecraft:trims/entity/humanoid_leggings/host",
        "minecraft:trims/entity/humanoid/flow",
        "minecraft:trims/entity/humanoid_leggings/flow",
        "minecraft:trims/entity/humanoid/bolt",
        "minecraft:trims/entity/humanoid_leggings/bolt"
      ]
    }
  ]
}</pre>
See where it says "examplematerial"? Replace it with your material and mod ID. Then, add a new entry for every material you have.

`blocks.json`:
<pre>{
  "sources": [
    {
      "type": "minecraft:directory",
      "prefix": "block/",
      "source": "block"
    },
    {
      "type": "minecraft:directory",
      "prefix": "item/",
      "source": "item"
    },
    {
      "type": "minecraft:directory",
      "prefix": "entity/conduit/",
      "source": "entity/conduit"
    },
    {
      "type": "minecraft:single",
      "resource": "minecraft:entity/bell/bell_body"
    },
    {
      "type": "minecraft:single",
      "resource": "minecraft:entity/decorated_pot/decorated_pot_side"
    },
    {
      "type": "minecraft:single",
      "resource": "minecraft:entity/enchanting_table_book"
    },
    {
      "type": "minecraft:paletted_permutations",
      "palette_key": "minecraft:trims/color_palettes/trim_palette",
      "permutations": {
        "amethyst": "minecraft:trims/color_palettes/amethyst",
        "copper": "minecraft:trims/color_palettes/copper",
        "diamond": "minecraft:trims/color_palettes/diamond",
        "diamond_darker": "minecraft:trims/color_palettes/diamond_darker",
        "emerald": "minecraft:trims/color_palettes/emerald",
        "gold": "minecraft:trims/color_palettes/gold",
        "gold_darker": "minecraft:trims/color_palettes/gold_darker",
        "iron": "minecraft:trims/color_palettes/iron",
        "iron_darker": "minecraft:trims/color_palettes/iron_darker",
        "lapis": "minecraft:trims/color_palettes/lapis",
        "netherite": "minecraft:trims/color_palettes/netherite",
        "netherite_darker": "minecraft:trims/color_palettes/netherite_darker",
        "quartz": "minecraft:trims/color_palettes/quartz",
        "redstone": "minecraft:trims/color_palettes/redstone",
        "resin": "minecraft:trims/color_palettes/resin",
        "examplematerial": "examplemod:trims/color_palettes/examplematerial"
      },
      "textures": [
        "minecraft:trims/items/helmet_trim",
        "minecraft:trims/items/chestplate_trim",
        "minecraft:trims/items/leggings_trim",
        "minecraft:trims/items/boots_trim"
      ]
    }
  ]
}</pre>
Do the same thing here.

If you've followed this correctly, you should be done! Congratulations!
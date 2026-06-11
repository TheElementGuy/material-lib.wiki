This is where the real magic of this library starts to kick in. There are (currently) five different "flavors" of `MaterialConfiguration` available:
* `CubicZirconiaTypeMaterialConfiguration` - for materials in the Overworld that must be smelted, but the final result is not an ingot
* `DiamondTypeMaterialConfiguration` - for materials in the Overworld that are just a gem
* `EndDiamondTypeMaterialConfiguration` - for materials in the End that are just a gem
* `IronTypeMaterialConfiguration` - for materials in the Overworld that must be smelted into an ingot, and have a nugget
* `NetherDiamondTypeMaterialConfiguration` - for materials in the Nether that are just a gem

You can request another flavor of `MaterialConfiguration` by creating a new issue.

First, decide which category each of your planned materials would be in.

Then, start with `() -> `. It is a supplier, after all! Then, create a `new FlavorOfMaterialConfiguration.Builder()`. Now call the following methods on it (similar to Item.Properties):

**Note:** in 1.21.11+, use `FlavorOfMaterialConfigurationBuilder` (ex. `new DiamondTypeBuilder()).

### `modId(String modId)` (REQUIRED)
Sets the mod ID for this material. Put your mod ID in there!

### `baseName(String name)` (REQUIRED)
Base name for the material. Note that this is not formatted. For example, "cubic_zirconia".

### `inGameName(String name)` (REQUIRED)
Properly formatted name for the material. For example, "Cubic Zirconia".

### `defaultProperties(Supplier<Item.Properties> properties)` (optional)
If your material has any default item properties, add them here. For example, `() -> new Item.Properties().fireResistant()` for fireproof items and tools.

### `toolMaterial(int durability, float speed, float attackDamageBonus, int enchantmentValue)` (REQUIRED)
This is just a method for describing the properties of the tools.
* `durability` - how many uses each tool has
* `speed` - how fast the thing is at mining
* `attackDamageBonus` - how much damage the thing does (sort of)
* `enchantmentValue` - how easy it is to enchant the thing
Look at the Minecraft wiki for typical values.

### `armorMaterial(int durability, int helmetDefense, int chestplateDefense, int leggingsDefense, int bootsDefense, int horseDefense, int enchantmentValue, Supplier<Holder<SoundEvent>> equipSound, float toughness, float knockbackResistance)` (REQUIRED)
`durability`, `xDefense`, and `enchantmentValue` are self-evident.
* `equipSound` - something along the lines of `() -> SoundEvents.ARMOR_EQUIP_GENERIC`
* `toughness` - extra defense
* `knockbackResistance` - knockback resistance
Look at the wiki for typical values. Also, there is an overload without toughness or knockbackResistance (they default to 0).

### `smeltingExperience(float experience)` (REQUIRED)
How much experience drops when you smelt it or its ore.

### `blockProperties(Supplier<MapColor> color, Supplier<SoundType> stepSound)` (REQUIRED)
* `color` - something along the lines of `() -> MapColor.RED`
* `stepSound` - the sound that plays when you step on the block; something along the lines of `() -> SoundType.METAL`

### `dropsPerOre(int drops)` (REQUIRED)
How many pieces of (raw) material drop from each ore block.

### `dropsPerOreMinMax(int min, int max)` (REQUIRED)
Ditto but variable, with a minimum and maximum.

### `dropsPerOre(int baseDrops, int extra)` (REQUIRED)
Ditto but with minimum and extra.

### `tier(MiningTier tier)` (REQUIRED)
Sets the mining tier. Something along the lines of `MiningTier.IRON`.

### `tier(MiningTier miningTier, MineabilityTier mineabilityTier)` (REQUIRED)
Sets the mining tier and mineability tier. This is for when you want the ore to be mineable by iron, but the material has stone mining level (like gold).

### `trimMaterialDescriptionColor(String colorHex)` (REQUIRED)
When you put a trim on armor, there is a little description with the material. That text has a color. Put the hex code in this method to set that.

### `animalArmorBefore(String animalArmorBefore)` (optional, 1.21.11+ only)
Sets the animal armor preceeding this material's animal armor in the inventory (ex. "leather").

### `usingHorseArmor()` (optional, 1.21.11+ only)
Allows for this material to have horse armor.

### `usingNautilusArmor()` (optional, 1.21.11+ only)
Allows for this material to have nautilus armor.

### `setBefore(String toolsBefore, String armorBefore, ResourceLocation itemBefore, ResourceLocation blockBefore, String rawBefore, String oreBefore)` (REQUIRED)
This is responsible for managing where things in the inventory go.
* `toolsBefore` - the raw name of the tools that YOUR material will go after. For example, "stone"
* `armorBefore` - the raw name of the armor that YOUR material will go after. For example, "chainmail"
* `itemBefore` - the ResourceLocation of the item that YOUR material will go after. For example, `ResourceLocation.fromNamespaceAndPath("minecraft", "gold_ingot")`. Note that there is an overload where you can pass in the item itself
* `blockBefore` - the ResourceLocation of the block that YOUR material will go after. For example, `ResourceLocation.fromNamespaceAndPath("minecraft", "iron_block")`. Note that there is an overload where you can pass in the block itself
* `rawBefore` - the raw (get it!) name of the raw material YOUR material will go after. For example, "gold". _Note that diamond-type materials don't have this parameter, because they don't have a raw material_
* `oreBefore` - the raw name of the ore YOUR material will go after. For example, "lapis". _Note that for end-type materials, you need to put the full name of the ore, such as "ancient_debris"_

### Ore Methods (REQUIRED)
In this library, there are four possible types of ore: small, medium, large, and extra. Extra is typically in a subset of biomes. You do not have to use all four. This is the reason there are four methods in the `MaterialConfiguration` builder.
* `oreConfigAll()` - small, medium, large, and extra
* `oreConfigNoExtra()` - small, medium, and large
* `oreConfigSimple()` - small and large
* `oreConfigSimleWithExtra` - small, large, and extra
You can request new methods in the issues tab.

Those four methods all want `OreGenConfig`s. That's why you can call `OreGenConfig.` followed by the size and rarity you want. All of the methods have approximately the same parameters, so I will go over each of the non-obvious ones:
* `distributionType` - either `OreDistribution.TRIANGLE` or `OreDistribution.UNIFORM`
* `numberPerChunk` - number of veins per chunk
* `chunksPerVein` - on average, how many chunks are needed to find a vein
* `dimension` - something like `Dimension.OVERWORLD`
* `biomes` - a tag for the biomes that the ore will generate in
* `biome` - a `ResourceKey` for the biome that the ore will generate in

### `spearMaterial(float swingDuration, float damageMultiplier, float delay, float dismountMaxDuration, float dismountMinSpeed, float knockbackMaxDuration, float knockbackMinSpeed, float damageMaxDuration, float damageMinSpeed)` (REQUIRED)
I...don't know what most of these do. Check the vanilla code for the typical value for each vanilla material, and then extrapolate from there. Sorry.

### `addLoot(LootItemSlot slot, LootModifierType type, String table, float chance)` (optional)
* `slot` - `LootItemSlot` is an enum with the different items that can be added. Should be self-explanatory
* `type` - either `LootModifierType.ADD` to add the item as a chance roll for **single** item loot tables, or `LootModifierType.EXTRA` to add the item as an additional drop for a chest or something
* `table` - the ID of the loot table: check the Minecraft data folder
* `chance` - chance of the item ocurring/being added

### `addModelException(String name, TexturedModel.Provider overrideTemplate)` (optional)
* `name` - the ID of the block that is being overwritten (e.g. `"starshard_block"`)
* `overrideTemplate` - the model that will be used for this block (all static fields in `TexturedModel`)

### `build()` (REQUIRED)
This is the last one you call, which returns the completed `MaterialConfiguration`.
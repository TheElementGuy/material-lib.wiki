You made it past the tough part! From now on, the data you inputted in Step 2b will automate the process. Your `ModMaterials.java` should look like the one in TEG's MMO now. If it doesn't, go back...

In the main mod file (see `src/main/java/net/theelementguy/tegmoremetals/MoreMetalsMod.java`), add this at the top of the class (right underneath `LOGGER`):
`public static final ModMaterials MATERIAL_PROVIDER = new ModMaterials();`

In the constructor, copy this in:
<pre>TEGMatLibItemProvider itemProvider = new TEGMatLibItemProvider(MATERIAL_PROVIDER);
itemProvider.registerItems(ModRegisters.ITEMS);

TEGMatLibBlockProvider blockProvider = new TEGMatLibBlockProvider(MATERIAL_PROVIDER);
blockProvider.registerBlocks(ModRegisters.BLOCKS, () -> ModRegisters.ITEMS);

TEGMatLibLootModifiers lootModifiers = new TEGMatLibLootModifiers(MATERIAL_PROVIDER);
lootModifiers.registerModifiers(ModRegisters.LOOT_MODIFIERS);

ModRegisters.register(modEventBus);</pre>

Blocks and items are done!

Paste this into the `addCreative` method:
<pre>TEGMatLibCreativeModeTabFiller.build(MATERIAL_PROVIDER, event);</pre>

Now for data. Create a file called `ModDataGenerators.java` (see `src/main/java/net/theelementguy/tegmoremetals/datagen/MoreMetalsDataGenerators.java`. Paste this in:
<pre>//paste in main mod class
@EventBusSubscriber(modid = ModClass.MOD_ID)
public class ModDataGenerators {

    @SubscribeEvent
    public static void gatherData(GatherDataEvent.Client event) {

        DataGenerator generator = event.getGenerator();
        PackOutput output = generator.getPackOutput();
        CompletableFuture<HolderLookup.Provider> provider = event.getLookupProvider();

        generator.addProvider(true, new TEGMatLibModelProvider(event, MATERIAL_PROVIDER));

        generator.addProvider(true, new TEGMatLibEquipmentAssetProvider(event, MATERIAL_PROVIDER));

        generator.addProvider(true, new TEGMatLibLanguageProvider(event, MATERIAL_PROVIDER));

        generator.addProvider(true, TEGMatLibBlockLootTableProvider.create(event, MATERIAL_PROVIDER));
        generator.addProvider(true, new TEGMatLibRecipeProvider.Runner(event, "[Mod Name Here]", MATERIAL_PROVIDER));

        BlockTagsProvider blockTagsProvider = new TEGMatLibBlockTagProvider(event, MATERIAL_PROVIDER);
        generator.addProvider(true, blockTagsProvider);
        generator.addProvider(true, new TEGMatLibItemTagProvider(event, MATERIAL_PROVIDER));
        generator.addProvider(true, new MoreMetalsBiomeTagsProvider(output, provider));

	TEGMatLibConfiguredFeatureProvider configuredFeatures = new TEGMatLibConfiguredFeatureProvider(MATERIAL_PROVIDER);
	TEGMatLibPlacedFeatureProvider placedFeatures = new TEGMatLibPlacedFeatureProvider(MATERIAL_PROVIDER);
	TEGMatLibBiomeModifierProvider biomeModifiers = new TEGMatLibBiomeModifierProvider(MATERIAL_PROVIDER);
	TEGMatLibTrimMaterialProvider trims = new TEGMatLibTrimMaterialProvider(MATERIAL_PROVIDER);

        generator.addProvider(true, new TEGMatLibDatapackProvider(event, ModClass.MOD_ID, configuredFeatures, placedFeatures, biomeModifiers, trims));
		generator.addProvider(true, new TEGMatLibGlobalLootModifierProvider(event, MATERIAL_PROVIDER));
    }

}</pre>

Datagen is done!

You may need to have your IDE auto-import. See TEG's MMO if you need assistance.

Unfortunately, there is still a _little_ bit more you have to do. First, you need textures. Second, you need a texture atlas. Onto the next step!
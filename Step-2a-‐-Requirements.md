In order to use this mod, you must supply two things.

First, you must have a `ModRegisters` class. The relevant file from TEG's MMO is `src/main/java/net/theelementguy/tegmoremetals/MoreMetalsRegisters.java`. This is so simple that you can just copy and paste:
<pre>public class MoreMetalsRegisters {

	public static final DeferredRegister.Items ITEMS = DeferredRegister.createItems(MoreMetalsMod.MOD_ID);
	public static final DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks(MoreMetalsMod.MOD_ID);
	public static final DeferredRegister<@NotNull MapCodec<? extends IGlobalLootModifier>> LOOT_MODIFIERS = DeferredRegister.create(NeoForgeRegistries.Keys.GLOBAL_LOOT_MODIFIER_SERIALIZERS, ModClass.MOD_ID);

	//Replace ModClass with your main mod class

	public static void register(IEventBus eventBus) {
		ITEMS.register(eventBus);
		BLOCKS.register(eventBus);
		LOOT_MODIFIERS.register(eventBus);
	}

}
</pre>

Next, you need a `ModMaterials` class. This is where the majority of the effort of this mod is. `ModMaterials` will implement `FullyConfiguredMaterialHolder`. See `src/main/java/net/theelementguy/tegmoremetals/matlib/MoreMetalsMaterials.java` for reference. Copy and paste in the following three methods and a field:

    //we will fill this later
    public List<Supplier<MaterialConfiguration>> MATERIALS = List.of();

	@Override
	public void setMaterialConfiguration(List<Supplier<MaterialConfiguration>> material) {
		MATERIALS = material;
	}

	public List<MaterialConfiguration> getMaterials() {
		return MATERIALS.stream().map(Supplier::get).toList();
	}

	@Override
	public String getModID() {
		return "tegmoremetals";
	}

Create a `private Supplier<MaterialConfiguration>` for each material you plan to add. In TEG's MMO, there are five added materials and thus five `private Supplier<MaterialConfiguration`. Do not copy these in. You will create them yourself in Step 2b - Creating Material Configurations.
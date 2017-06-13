```java
public class SteelSword extends ItemSword
{
	private final String name = "SteelSword";
	
	public ExampleSword(ToolMaterial material)
	{
		super(material);
		setRegistryName(name);
		setUnlocalizedName(BaseMod.MODID + "_" + name);
		setCreativeTab(ExampleCode.exampleTab);
		GameRegistry.register(this);
	}
	
	public String getName()
	{
		return name;
	}
}


public static ToolMaterial exampleToolMaterial = EnumHelper.addToolMaterial(
   "exampleToolMaterial", 3, 192, 5.0F, 1.5F, 12);
public static ArmorMaterial exampleArmorMaterial = EnumHelper.addArmorMaterial(
   "exampleArmorMaterial", "wurscht", 20, new int[] {6, 16, 12, 6}, 12, null, 0);

steelHelmet = new SteelArmor(steelArmorMaterial, 0, EntityEquipmentSlot.HEAD);
steelChestplate = new SteelArmor(steelArmorMaterial, 0, EntityEquipmentSlot.CHEST);
steelLeggings = new SteelArmor(steelArmorMaterial, 0, EntityEquipmentSlot.LEGS);
steelBoots = new SteelArmor(steelArmorMaterial, 0, EntityEquipmentSlot.FEET);

renderItem.getItemModelMesher().register(steelHelmet, 0, new ModelResourceLocation(
   BaseMod.MODID + ":" + ((SteelArmor) steelHelmet).getName(), "inventory"));
renderItem.getItemModelMesher().register(steelChestplate, 0, new ModelResourceLocation(
   BaseMod.MODID + ":" + ((SteelArmor) steelChestplate).getName(), "inventory"));
renderItem.getItemModelMesher().register(steelLeggings, 0, new ModelResourceLocation(
   BaseMod.MODID + ":" + ((SteelArmor) steelLeggings).getName(), "inventory"));
renderItem.getItemModelMesher().register(steelBoots, 0, new ModelResourceLocation(
   BaseMod.MODID + ":" + ((SteelArmor) steelBoots).getName(), "inventory"));

renderItem.getItemModelMesher().register(exampleSword, 0, new ModelResourceLocation(
   BaseMod.MODID + ":" + ((ExampleSword) exampleSword).getName(), "inventory"));

```
`stroke(red,green,blue);`
`strokeWeight(thickness);`
`noStroke();`
`noFill();`

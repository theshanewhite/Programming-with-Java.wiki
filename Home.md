```java
		
		switch (armorType.getSlotIndex())
		{
		case 4:
			armorTypeName = "Helmet";
			break;
			
		case 3:
			armorTypeName = "Chestplate";
			break;
			
		case 2:
			armorTypeName = "Leggings";
			break;
			
		case 1:
			armorTypeName = "Boots";
			break;
		}

		setUnlocalizedName(BaseMod.MODID + "_" + name + armorTypeName);
		setRegistryName(name+armorTypeName);
		setCreativeTab(ExampleCode.exampleTab);
		
		GameRegistry.register(this);
```
`stroke(red,green,blue);`
`strokeWeight(thickness);`
`noStroke();`
`noFill();`

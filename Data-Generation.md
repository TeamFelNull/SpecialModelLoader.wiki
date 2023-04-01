Special Model Loader provides a helper for automatic generation of model JSONs with data generators.

```
SpecialModelDataGenHelper.generateObjModel(item, modelLocation, flipV, ambientOcclusion, particle, output);
```

Available by calling from `FabricModelProvider#generateItemModels`.

```java
@Override
public void generateItemModels(ItemModelGenerators itemModelGenerator) {
   SpecialModelDataGenHelper.generateObjModel(SMLTestItems.OBJ_MODEL_ITEM, new ResourceLocation(SMLTest.MODID, "models/item/example_model.obj"), true, false, null, itemModelGenerator.output);
}
```
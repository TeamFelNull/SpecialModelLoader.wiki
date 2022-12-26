# Specify the model to read with Json
When loading a special model with this mod, specify it in much the same way as a vanilla model.  
In "parent" write the model type (currently only obj is supported) and in "model" write the path to the model file to be loaded.

```json
{
  "parent": "special-model-loader:builtin/obj",
  "model": "modid:models/item/sea_cheken_pack/sea_chicken.obj"
}
```
In the case of OBJ, the mtl file is read from the same hierarchy as the .obj file.

The ability to invert the V-coordinates of a texture also exists.  
This may be required for Obj files output from Blender, etc.  
Specify true for "flip_v".

```json
{
  "parent": "special-model-loader:builtin/obj",
  "model": "modid:models/item/sea_cheken_pack/sea_chicken.obj",
  "flip_v": true
}
```
When using particles, such as in block models, "particle" can be used to specify the position of the particle's texture.

```json
{
  "parent": "special-model-loader:builtin/obj",
  "model": "modid:models/item/sea_cheken_pack/sea_chicken.obj",
  "particle": "minecraft:block/sand"
}
```
”display", "gui_light", and "ambientocclusion" can be changed as in the vanilla Json model.

```json
{
  "parent": "special-model-loader:builtin/obj",
  "model": "modid:models/item/sea_cheken_pack/sea_chicken.obj",
  "gui_light": "side",
  "ambientocclusion": true
}
```
## Forge Compatible
If a description exists for loading Forge's OBJ loader, it will be loaded as the model specified as "special-model-loader:builtin/obj".  
This feature is useful when using a common Json between Forge and Fabric, such as a project using ArchitecturyApi.

```json
{
  "loader": "forge:obj",
  "model": "modid:models/item/parabolic_antenna/parabolic_antenna.obj"
}
```
## Data Generator
This mod provides a helper for automatic generation of Json models by data generators.  

```java
SpecialModelDataGenHelper.generateObjModel(item,modelLocation,flipV,ambientOcclusion,particle,output);
```
Available by calling from generateItemModels in FabricModelProvider.

```java
 @Override
    public void generateItemModels(ItemModelGenerators itemModelGenerator) {
        SpecialModelDataGenHelper.generateObjModel(SMLTestItems.OBJ_MODEL_ITEM, new ResourceLocation(SMLTest.MODID, "models/item/sea_cheken_pack/sea_chicken.obj"), true, false, null, itemModelGenerator.output);
    }
```
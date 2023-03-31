# 1. Create and prepare a 3D model.
If you already have a 3D model, **skip to:** [Create your JSON model.](https://github.com/starboyceleste/SpecialModelLoader-wiki/wiki/How-To-Use#create-your-json-model)

Use your preferred 3D software to model and export your model to a OBJ format. Your prepared model should consist of: 
* An OBJ file (.obj) - This defines the 3D geometry of your model and specifies which textures to use for each "part" and how they are applied.
* A MTL file (.mtl) - This defines the name of your materials, their properties, and their textures. This can be used by more than one model.
* Texture files (.png, .jpeg, .bmp)

By default, it's generally safe to save all of these files together as-is somewhere in your assets folder without further modification. _(assets/yourname/models/block ..)_ However, if you'd like to separate your textures, materials, and models, you will most likely need to modify the resource locations within your files.
## Advanced:
### Using a custom resource location.
```mtl
#Change your namespace
newmtl material1
map_Kd namespace:block/texture1
#To learn more about material specifications, https://www.loc.gov/preservation/digital/formats/fdd/fdd000508.shtml
newmtl material2
Ka 1.000000 1.000000 1.000000
Kd 0.640000 0.640000 0.640000
Ks 0.500000 0.500000 0.500000
Ns 96.078431
Ni 1.000000
d 1.000000
illum 0 
map_Kd namespace:block/texture2
newmtl material3
Ka 1.000000 1.000000 1.000000
Kd 0.640000 0.640000 0.640000
Ks 0.500000 0.500000 0.500000
Ns 96.078431
Ni 1.000000
d 1.000000
illum 0 
map_Kd namespace:block/texture3
```
### Using a single MTL file.

## Common problems:
### Blockbench: Exporting to .OBJ isn't available.
When starting your project in Blockbench, select the **Generic Model** template or go to **File/New/Generic Model**.

For existing projects, go to **File/Convert Project** and select **Generic Model**.

# 2. Create your JSON model.
## 2a. Add your model to your project assets.

## 2b.

When adding a special model, construct it in much the same way as a vanilla JSON model.
In "parent" write the model type (currently only obj is supported) and in "model" write the path to the model file to be loaded.

```json
{
  "parent": "special-model-loader:builtin/obj",
  "model": "modid:models/item/sea_cheken_pack/sea_chicken.obj"
}
```

## 3. Specify the model to read with JSON. 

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

Available by calling from "FabricModelProvider#generateItemModels".

```java
@Override
public void generateItemModels(ItemModelGenerators itemModelGenerator) {
   SpecialModelDataGenHelper.generateObjModel(SMLTestItems.OBJ_MODEL_ITEM, new ResourceLocation(SMLTest.MODID, "models/item/sea_cheken_pack/sea_chicken.obj"), true, false, null, itemModelGenerator.output);
}
```
# Using Obj Models
To use an Obj model, an OBJ file (.obj) and a material file (.mtl) are required.  
Material files are loaded from the same hierarchy as Obj files.  
Prepare both of them and place them in the model directory of the resource.

In the example, it is placed in "model/item/monkey".  
![Img](https://cdn.discordapp.com/attachments/358878159615164416/1058084430532587720/2022-12-30_03h09_32.png)

Describe the .obj location in the model json as follows.  
Obj models output by Blender may require flip_v, please check if you actually need it or not to make sure that the textures are well displayed.
```json
{
  "parent": "special-model-loader:builtin/obj",
  "model": "modid:models/item/monkey/monkey.obj",
  "flip_v": true
}
```

Adjust rotation, scale, and translation in display as needed.
```json
{
  "parent": "special-model-loader:builtin/obj",
  "model": "modid:models/item/monkey/monkey.obj",
  "flip_v": true,
  "display": {
    "gui": {
      "rotation": [ 30, 225, 0 ],
      "translation": [ 0, 0, 0],
      "scale":[ 0.625, 0.625, 0.625 ]
    },
    "ground": {
      "rotation": [ 0, 0, 0 ],
      "translation": [ 0, 3, 0],
      "scale":[ 0.25, 0.25, 0.25 ]
    },
    "fixed": {
      "rotation": [ 0, 0, 0 ],
      "translation": [ 0, 0, 0],
      "scale":[ 0.5, 0.5, 0.5 ]
    },
    "thirdperson_righthand": {
      "rotation": [ 75, 45, 0 ],
      "translation": [ 0, 2.5, 0],
      "scale": [ 0.375, 0.375, 0.375 ]
    },
    "firstperson_righthand": {
      "rotation": [ 0, 45, 0 ],
      "translation": [ 0, 0, 0 ],
      "scale": [ 0.40, 0.40, 0.40 ]
    },
    "firstperson_lefthand": {
      "rotation": [ 0, 225, 0 ],
      "translation": [ 0, 0, 0 ],
      "scale": [ 0.40, 0.40, 0.40 ]
    }
  }
}
```
## How to specify textures
Almost the same method as the Forge Obj loader.  
Simply change the value of map_Kd in the material file to the resource location.

```obj
newmtl tex
Ns 250.000000
Ka 1.000000 1.000000 1.000000
Kd 0.800000 0.800000 0.800000
Ks 0.500000 0.500000 0.500000
Ke 0.000000 0.000000 0.000000
Ni 1.450000
d 1.000000
illum 2
map_Kd minecraft:block/amethyst_block
```
Check [Test](https://github.com/TeamFelnull/SpecialModelLoader/tree/main/src/test) for more details.
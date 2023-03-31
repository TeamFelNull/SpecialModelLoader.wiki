
Models that use [Forge's native OBJ loader](https://docs.minecraftforge.net/en/1.19.x/rendering/modelloaders/) can also be loaded using SML. No changes are necessary. This is useful when using a shared JSON between Forge and Fabric, such as Architectury API projects.

```json
{
  "loader": "forge:obj",
  "model": "examplemod:models/item/example_model.obj"
}
```
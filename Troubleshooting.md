# If the model doesn't load
If the model loading scope is not specified, it will not be loaded.  
Please check [Specify the scope of Model loading](https://github.com/TeamFelnull/SpecialModelLoader/wiki/Getting-Started#specify-the-scope-of-model-loading)

```java
public class ExampleModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        SpecialModelLoaderEvents.LOAD_SCOPE.register(location -> ExampleMod.MODID.equals(location.getNamespace()));
    }
}
```
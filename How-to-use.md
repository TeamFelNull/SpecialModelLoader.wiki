# Add SpecialModelLoader to your project
To use this mod, you must first add it to your project's dependencies.

## build.gradle
FelNull Maven needs to be added to the repository
```gradle
repositories {
    maven {
        name = "FelNull Maven"
        url = "https://maven.felnull.dev"
    }
}
```

Feel free to rewrite the version.
```gradle
dependencies {
    modApi "dev.felnull:special-model-loader:1.0.0-pre.1"
    
    //Required if you want this mod to be embedded by jar-in-jar
    include "dev.felnull:special-model-loader:1.0.0-pre.1"
}
```
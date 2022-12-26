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
The version specified in dependencies should be rewritten to the version to be used.
```gradle
dependencies {
    modApi "dev.felnull:special-model-loader:1.0.0-pre.1"
    
    //Required if you want this mod to be embedded by jar-in-jar
    include "dev.felnull:special-model-loader:1.0.0-pre.1"
}
```
## Startup Confirmation
If the dependency was successfully added, special-model-loader should appear in the list of mods loaded when the client starts.  

![Img](https://cdn.discordapp.com/attachments/358878159615164416/1056943860762284113/2022-12-26_23h37_13.png)
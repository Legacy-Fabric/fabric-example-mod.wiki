## `fabric-loom` >= 1.7
Vineflower is now the default decompiler and doesn't need any special command anymore.

```sh
./gradlew genSources
```

## `fabric-loom` >= 1.4
Since fabric-loom 1.4 the Vineflower decompiler is now included in loom and doesn't need be added with any additional plugin or configuration.

To decompile Minecraft with Vineflower run:
```sh
./gradlew genSourcesWithVineflower
```

## `fabric-loom` <= 1.3

By default the `genSources` task uses the fabric [cfr](https://github.com/FabricMC/cfr) decompiler to generate Minecraft sources. \
Vineflower is a decompiler which contains many enhancements and generally produces much better source code. \
With the [loom-vineflower](https://github.com/Juuxel/loom-vineflower) plugin it is possible to integrate it directly into your project.

For more info see https://github.com/Juuxel/loom-vineflower#readme

### Usage example

```groovy
// build.gradle

plugins {
    id "io.github.juuxel.loom-vineflower" version "1.11.0"
}
```

Instead of `genSources`, you can now run:
```sh
./gradlew genSourcesWithVineflower
```
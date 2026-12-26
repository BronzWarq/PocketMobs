# PocketMobs

Build the plugin with Maven. Install LoneLibs 1.0.54 from the [upstream release](https://github.com/LoneDev6/SpigotPluginsVariousConfigsExamples/releases/tag/old-versions) in your local Maven repository before packaging:

```sh
mvn install:install-file -Dfile=LoneLibs_1.0.54.jar -DgroupId=dev.lone -DartifactId=LoneLibs -Dversion=1.0.54 -Dpackaging=jar
mvn package
```

The packaged plugin is written to `target/PocketMobs.jar`.

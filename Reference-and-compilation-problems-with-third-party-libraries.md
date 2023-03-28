In mod development projects, it is sometimes common to use third-party libraries, often mods, for which tutorials are given in the [Fabric Wiki](https://fabricmc.net/wiki/tutorial:libraries).

But sometimes third-party libraries are not mods, they are just ordinary Java third-party libraries, which can run normally in the development environment when referenced, but compiling into jar files will cause the game to crash. This is often because the Java environment in which Minecraft runs does not have these libraries. For this mod, the following crash case is the case:
- For this project, we introduced the VOSK API as a speech recognition library, as introduced in `build.gradle`:
``` groovy
dependencies {
    // To change the versions see the gradle.properties file
    minecraft "com.mojang:minecraft:${project.minecraft_version}"
    mappings "net.fabricmc:yarn:${project.yarn_mappings}:v2"
    modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"

        // Fabric API. This is technically optional, but you probably want it anyway.
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_version}"

    // Thrid party mod libraries
    modApi("com.terraformersmc:modmenu:${modmenu_version}") { exclude(module: "fabric-api") }
    modImplementation "maven.modrinth:midnightlib:${midnightlib_version}"

    // Thrid party Java libraries
    implementation "com.alphacephei:vosk:${vosk_version}"  // 0.3.45
    }
```
- But the original `build.gradle` Jar compilation task looks like this:
``` groovy
jar {
    from("LICENSE") {
        rename {"${it}_${project.archivesBaseName}"}
    }
}
```
- Obviously, this will cause the 3rd party library Vosk not to compile into the Jar file, and the lack of Vosk library will cause the game to crash. Here is a partial crash log:
``` java
Unhandled game exception
java.lang.NoClassDefFoundError: org/vosk/Model
	at github.jaffe2718.mcmti.client.event.EventHandler.lambda$register$1(EventHandler.java:40) ~[Fabric-Microphone-Text-Input-Mod.jar:?]
	at net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientLifecycleEvents.lambda$static$0(ClientLifecycleEvents.java:38) ~[fabric-lifecycle-events-v1-2.2.4+1b46dc7890-443a74e95eb17a8f.jar:?]
	at net.minecraft.class_310.handler$zee000$onStart(class_310.java:3984) ~[client-intermediary.jar:?]
	at net.minecraft.class_310.method_1514(class_310.java:747) ~[client-intermediary.jar:?]
	at net.minecraft.client.main.Main.method_44604(Main.java:244) [client-intermediary.jar:?]
	at net.minecraft.client.main.Main.main(Main.java:51) [client-intermediary.jar:?]
	at net.fabricmc.loader.impl.game.minecraft.MinecraftGameProvider.launch(MinecraftGameProvider.java:461) [fabric-loader-0.14.14.jar:?]
	at net.fabricmc.loader.impl.launch.knot.Knot.launch(Knot.java:74) [fabric-loader-0.14.14.jar:?]
	at net.fabricmc.loader.impl.launch.knot.KnotClient.main(KnotClient.java:23) [fabric-loader-0.14.14.jar:?]
Caused by: java.lang.ClassNotFoundException: org.vosk.Model
	at jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641) ~[?:?]
	at java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[?:?]
	at net.fabricmc.loader.impl.launch.knot.KnotClassDelegate.loadClass(KnotClassDelegate.java:226) ~[fabric-loader-0.14.14.jar:?]
	at net.fabricmc.loader.impl.launch.knot.KnotClassLoader.loadClass(KnotClassLoader.java:112) ~[fabric-loader-0.14.14.jar:?]
	at java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[?:?]
	... 9 more
```
- So when you compile the Jar file, you must compile the referenced third-party libraries into the final Jar file, you should write in `build.gradle` like this:
``` groovy
jar {
    from("LICENSE") {
        rename { "${it}_${project.archivesBaseName}"}
    }
    from {
        configurations.compileClasspath.findAll() {
            it.name.endsWith(".jar") && it.name.contains("vosk") && !it.name.contains("sources") && !it.name.contains("javadoc")  // compile with vosk
        }.collect {
            zipTree(it)
        }
    }
}
```

In this way, your compiled mod jar file can be used normally.During your secondary development process, if you introduce other third-party Java libraries, you need to set up the same setup to compile the third-party libraries, otherwise the mod will not work properly.

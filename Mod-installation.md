## Overview
Fabric Microphone Text Input is a mod for Minecraft that allows players to input text through their microphone. There are two versions available, 1.0.x and 1.1.x, each with its own set of installation requirements. Before installing either version, players must have a Minecraft client with Fabric Loader installed. Additionally, there are several pre-requisite mods that must be installed before using Fabric Microphone Text Input. The installation of the two versions is slightly different. This document will now introduce the installation methods of the two versions of the mod in detail.

## Preparation in advance
No matter which version of the module is used, a suitable version of Minecraft is required(for specific information, please consult [Modernth](https://modrinth.com/mod/microphone-text-input/versions#all-versions)). Therefore, you must install the appropriate version of the Minecraft Java Edition client with Fabric Loader (it is recommended to adapt to the latest stable version of the current Minecraft version). It is recommended that you download and install it from the [FabricMC](https://fabricmc.net/use/installer/) official website or from your third-party launcher.

Both versions of [this mod](https://modrinth.com/mod/microphone-text-input) require the `Fabric API` as a dependency. Please download and install it from [Modrinth](https://modrinth.com/mod/fabric-api) in the `mods` folder of the corresponding version of your Minecraft installation directory, or you can download and automatically install the `Fabric API` using a third-party launcher.

## For 1.0.x

This version has no other dependencies except for the `Fabric API`, and does not require any other configuration. You only need to download the mod for this version and place it in the `mods` folder.

## For 1.1.x

This version also requires [MidlightLib](https://modrinth.com/mod/midnightlib) and [Mod Menu](https://modrinth.com/mod/modmenu) as dependencies. Please download and install them from `Modrinth`. For specific versions of `MidlightLib` and `Mod Menu` required, please consult [Modrinth|Microphone Text Input](https://modrinth.com/mod/microphone-text-input/versions#all-versions). 

In 1.1. x, in addition to installing the module, it is also necessary to configure the module to correctly invoke the acoustic model, otherwise the module will not work properly. For specific methods, see [Mod configuration - (Basic)](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/wiki/Mod-configuration-(Basic))

## Recommendation
The accuracy of speech recognition in 1.1.x and later versions is much higher than 1.0.x, and custom acoustic models are also supported. Therefore, it is recommended that users choose 1.1.x or later versions as much as possible. Although the configuration of these versions may be somewhat complex, the use effect is theoretically better.

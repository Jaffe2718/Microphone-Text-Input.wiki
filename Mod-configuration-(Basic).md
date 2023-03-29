## Overview

Here is a user configuration tutorial for version 1.1.x (version 1.0.x does not require any configuration). These configurations are essential for whether the mod can perform voice recognition normally. In particular, please read this basic configuration tutorial carefully and refer to this chapter to complete the module configuration based on your actual situation. This is a necessary condition for the normal operation of the module!

## Download and extract acoustic models (required)

Same as [Developer Documentation|How to download acoustic models](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/wiki/How-to--download-acoustic-models), You need to download the acoustic model you need from [VOSK Models](https://alphacephei.com/vosk/models).

After downloading, you need to extract the entire folder of the acoustic model inside to the appropriate path, and remember this path, which needs to be used in the next configuration step.

![images](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/blob/1.1.0-1.19.2/doc/wiki/extract.png)

It is recommended that you extract the folder of this acoustic model to `...\.minecraft\versions\YOUR_ GAME_ VERSION\.mcmti\models`, if the folders do not exist, you can create them, here is an example:

![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/blob/1.1.0-1.19.2/doc/wiki/extract_example.png)

## Configuring acoustic model in the game (required)
1. Launch Minecraft and enter the game;
2. Click the `Mods` button in the main menu;
3. Click the `settings button` of the Fabric Microphone Text Input mod, 
![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/blob/1.1.0-1.19.2/doc/ModSettingBtn.png) 
then you will enter the configuration UI of `Fabric Microphone Text Input Mod`;
4. Fill the absolute path of the language model like this:
![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/blob/1.1.0-1.19.2/doc/Config_abs_path.png)
and save your configuration.
5. Restart Minecraft and enter the game.
6. Enter a world of game and press `V` to recognize the text and automatically send as a chat message.


## What's more?
For more infomation, please read this wiki [Module-Configuration-(Advanced)](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/wiki/Module-Configuration-(Advanced))
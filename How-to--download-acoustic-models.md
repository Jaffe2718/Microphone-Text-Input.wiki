### Download
Please download the required acoustic model from [VOSK Models](https://alphacephei.com/vosk/models), the Chinese model is used as an example here.

![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/blob/1.1.0-1.19.2/doc/wiki/vosk_mdl_web.png)

It is a fact that there are two types of models - big and small.Small model typically is around 50Mb in size. Big models require several GB of storage, and require up to 16Gb in memory, which is for servers and is obviously not suitable for personal computers. Therefore, this document only recommends downloading the small model here.

### Extract files
Unzip the entire acoustic model folder to the appropriate path, remember this path, and set the absolute path of this folder in the mod in the development environment.

![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/blob/1.1.0-1.19.2/doc/wiki/extract.png)

### Follow-up Steps
Since this mod uses the MidlightLib mod library as a dependent setting library, you need to enter the absolute path of the model you downloaded in the Minecraft mod settings of the developer's game debugging mode, which is identical to the Minecraft setting method of the user. Alternatively, as a developer, you can also modify the 'run/config/mcmti.json' in the Minecraft debug run path, there is an example:
``` json
{
  "acousticModelPath": "absolute/path/to/your/acoustic/model",
  "cacheSize": 2048,
  "sampleRate": 16000,
  "encoding_repair": false,
  "srcEncoding": "GBK",
  "dstEncoding": "Unicode"
}
```


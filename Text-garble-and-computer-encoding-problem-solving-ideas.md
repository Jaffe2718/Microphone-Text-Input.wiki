## The output is messy code may refer to the default encoding for your project, IDE, or system
Sometimes, due to some factors such as inconsistent or incorrect computer text encoding, the chat output may be garbled. Here is a case where a message originally from UTF-8 encoded speech recognition for simplified Chinese text is forcibly decoded using GBK encoding, resulting in garbled code.

![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/tree/1.1.0-1.19.2/doc/wiki/messy_code.png)

### Due to many factors that can cause garbled code, please check and adjust your computer configuration according to the following points. In theory, it can solve most garbled code problems caused by computer encoding errors:
- Check the encoding of the project.
> In `build.gradle` you can check `tasks.withType(JavaCompile).configureEach` and add `it.options.encoding = 'UTF-8'`. There is an example:
> ```groovy
> tasks.withType(JavaCompile).configureEach {
>    it.options.encoding = 'UTF-8'
> }
> ```
- Check the encoding of the IDE.
> 1. In IntelliJ IDEA you can check the encoding of the project in the `File` -> `Settings` -> `Editor` -> `File Encodings`, and make sure that the `Project Encoding` is `UTF-8`.
>
> ![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/tree/1.1.0-1.19.2/doc/IDEA-Encoding.png)
>
> 2. And then you can check the encoding of the IDE in the `Help` -> `Edit Custom VM Options`, ensure that these two lines of code are added to the IDE's configuration file:
``` plaintext
-Dconsole.encoding=UTF-8
-Dfile.encoding=UTF-8
```
- Check the encoding of the system.
> For example, if your operating system is Windows 11, you can check the encoding of the system in `Control Panel` -> `Clock, Language, and Region` -> `Region` -> `Administrative` -> `Change system locale`, and use `Beta: Use Unicode UTF-8 for worldwide language support` instead of `Beta: Use Unicode UTF-8 for worldwide language support` like this:
>
> ![image](https://github.com/Jaffe2718/Fabric-Microphone-Text-Input/tree/1.1.0-1.19.2/doc/W11-region.png)
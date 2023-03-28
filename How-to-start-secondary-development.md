## Prepare the environment
At this point in the secondary development project, you need to pre-configure the Java development environment on your computer.
To install the development environment, perform the following steps:
1. Install Java Development Kit 17
> - To ensure the stability of your Development environment, use Java SE Development Kit instead of OpenJDK, and download the latest version of Java17 from [Oracle's official website](https://www.oracle.com/cn/java/technologies/downloads/#java17) (do not download Java18 or Java19).
2. Install IDE
> - [Jetbrains IDEA](https://www.jetbrains.com/idea/) is recommended, both the community edition or the ultimate edition is available.
3. Install git
> - git is an essential tool for version control to clone the source code of your project, please download and install it at [Git](https://git-scm.com/), the latest version is recommended.
4. Install Minecraft Development plugin
> - [Minecraft Development](https://plugins.jetbrains.com/plugin/8327-minecraft-development) is a plugin used to develop Minecraft mods. Install it for your IDE.

- This is a list of things to configure

| Dependency            | Type                               | Recommended Configuration      | Description                                                           |
| --------------------- | ---------------------------------- | ------------------------------ | --------------------------------------------------------------------- |
| JDK17                 | Development Kit                    | Java SE Development Kit 17.0.6 | The Java development environment toolkit on which the project depends |
| IntelliJ IDEA         | Integrated Development Environment | Latest Version                 | The IDE used to develop the project                                   |
| git                   | Version Control System             | Latest Version                 | The version control system used to manage the project                 |
| Minecraft Development | IntelliJ IDEA Plugin               | Latest Version                 | The plugin used to develop Minecraft mods                           |

## Clone the project
Clone the project from my GitHub Repository
`git clone https://github.com/Jaffe2718/Fabric-Microphone-Text-Input.git`

## Run the gradle build task
Open the project in IntelliJ IDEA and run `gradle build` task, wait for it to finish loading.
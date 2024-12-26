# Build Instructions

This page provides instructions for building MCio components from source. Note that for most users, installing mcio_remote via pip and using the the mcio command / API to set up Minecraft is recommended.

## Building MCio Mod

This follows the same pattern as other Fabric mods.

Basically, install Java 21. Then:
```
git clone https://github.com/twoturtles/MCio.git
cd MCio
./gradlew build
./gradlew runClient
```
If you want to work on the code, make sure you're using the free [IntelliJ](https://www.jetbrains.com/idea/download/) community edition and the Minecraft development [plugin](https://plugins.jetbrains.com/plugin/8327-minecraft-development). See the Fabric [docs](https://fabricmc.net/develop/) for more info.

## Building mcio_remote

```
git clone https://github.com/twoturtles/mcio_remote.git
cd mcio_remote
hatch build
hatch shell
mcio ...

# To get a development environment:
hatch shell dev
```

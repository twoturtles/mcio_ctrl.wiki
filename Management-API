# Management API

mcio_ctrl provides an API for Minecraft instance and world management, including installing and launching.

>Note: Minecraft and Java are installed directly from Mojang. And, the needed mods (Fabric, MCio) are installed directly from Modrinth.

## Library Overview
* `instance.py` - Contains classes for managing Minecraft instances - `Installer`, `Launcher`, `InstanceManager`
* `world.py` - World creation, copying, deleting
* `server.py` - Used internally for world creation. Probably not needed for users.
* `util.py`
  * `logging_init` and `logging_add_arg` - Useful for setting up logging for mcio_ctrl.
  * `OptionsTxt` - Read/write Minecraft options.txt and server.properties
  * Other internal utilities
* `config.py` - Manages mcio.yaml. Used internally. Probably not needed by users.
* `gui.py` - OpenGL / glfw based frame display. Used by the gym environments for render().
* `mcio_gui.py` - Provides a human interface to control Minecraft through MCio.


## Directory Structure

In the background, mcio_ctrl stores everything under a single (configurable) directory (`~/.mcio/` by default). This directory is referred to as the `mcio_dir` in code and the mcio command. 


```
ls ~/.mcio
instances     mcio.yaml     servers       world_storage
```

* `instances` is where Minecraft installations go. You can have multiple installations; each will be in a directory under instances. Each installation includes its own configuration, java runtime, and worlds.

* `mcio.yaml` contains configuration that is saved as you install instances and create and move worlds. The API and mcio command will automatically update this.

* `servers` contains installations of the stand-alone Minecraft server from Mojang. This is automatically installed and used by the world generation API. Servers are only used for world generation.

* `world_storage` in a central repository for Minecraft worlds. After generation, the world is saved here. You can use the mcio command or API to copy worlds between storage and Minecraft instances. This way you can preserve a world with a certain setup in world_storage, and copy it over to an instance to start a fresh session.

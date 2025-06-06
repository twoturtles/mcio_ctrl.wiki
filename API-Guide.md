# Overview

* Please read [Getting Started](Getting-Started) section for background.
* The `mcio_ctrl` API provides two main functionalities. First is the **agent api** for controlling Minecraft through the MCio mod. The second is a **management api** for installing, launching and managing Minecraft instances.

### Tip
When iterating on agent code, it’s helpful to start Minecraft once using the `mcio` CLI, then reconnect the agent from Python code without restarting the game each time.

```
# From the command line
MCIO_MODE=sync mcio inst launch DemoInstance -w DemoWorld
```

```
# Agent code
import mcio_ctrl as mcio
from mcio_ctrl.envs import mcio_env

opts = mcio.types.RunOptions.for_connect()
env = mcio_env.MCioEnv(opts)
env.reset()
...
```


# Agent API

* Gymnasium Environments (`mcio_ctrl/envs/`)
  * `minerl_env.py` - Compatible with the MineRL 1.0 action / observation spaces
  * `mcio_env.py` - Another simple environment. Exposes more features than MineRL env.
  * `base_env.py` - Environment base class. Simplifies custom environment creation.
* `controller.py` - Lower level connection to MCio. Used by the Gym Envs.
* `network.py` - Protocol definitions and socket handling. Used by controller.py.

## High-level usage

The MCio mod provides a low-level interface to Minecraft. This opens up the possibility of creating many different types of gym environments, with customizable actions and observation spaces.

Along with the action space, there are various control functions available. In particular, you can send [Minecraft commands](https://minecraft.fandom.com/wiki/Commands) (`summon`, `teleport`, `time`, `weather`, etc.) to set up the environment within Minecraft. 

When the menu or inventory are open in Minecraft, a white arrow rendered at the cursor location. The default cursor is the one used in the MineRL project.

### There are two sample environments.

## 1) [MCioEnv](../blob/main/mcio_ctrl/envs/mcio_env.py)

This environment mimics the normal Minecraft controls and contains some addional state beyond the frame in the observation space.

See [tutorial.py](../blob/main/examples/tutorial.py) for a simple working example.

### Action Space
```
Dict({
    'W': Discrete(2),
    'A': Discrete(2),
    'S': Discrete(2),
    'D': Discrete(2),
    'SPACE': Discrete(2),
    'E': Discrete(2),
    'F': Discrete(2),
    'Q': Discrete(2),
    'LEFT_CONTROL': Discrete(2),
    'LEFT_SHIFT': Discrete(2),

    '1': Discrete(2),
    '2': Discrete(2),
    '3': Discrete(2),
    '4': Discrete(2),
    '5': Discrete(2),
    '6': Discrete(2),
    '7': Discrete(2),
    '8': Discrete(2),
    '9': Discrete(2),

    'LEFT_BUTTON': Discrete(2),
    'MIDDLE_BUTTON': Discrete(2),
    'RIGHT_BUTTON': Discrete(2),

    'cursor_delta': Box(low=-1200, high=1200, shape=(2,), dtype=int32)
})
```

`cursor_delta` is the relative movement of the mouse in pixels, which corresponds with a change in the player's viewpoint or cursor movement in the inventory.

### Observation Space

```
Dict({
    'frame': Box(low=0, high=255, shape=(480, 854, 3), dtype=uint8),
    'pos': Box(low=-inf, high=inf, shape=(3,), dtype=float32),
    'pitch': Box(low=-90.0, high=90.0, shape=(1,), dtype=float32),
    'yaw': Box(low=-180.0, high=180.0, shape=(1,), dtype=float32)
})
```

`frame` is a numpy array of the specified size. You can set the frame size when initializing the environment.

> Note: The raw action and observation spaces provided by MCio have other entries, but these are the ones exposed by this environment.

## 2) [MinerlEnv](../blob/main/mcio_ctrl/envs/minerl_env.py)

This environment is compatible with the [MineRL 1.0](https://github.com/minerllabs/minerl) action and observation [spaces](https://minerl.readthedocs.io/en/latest/environments/index.html). Hopefully this makes it easy to test MineRL agents on MCio.

See [minerl_tutorial.py](../blob/main/examples/minerl_tutorial.py) for a simple working example.

### Action Space
```
Dict({
    'forward': Discrete(2),
    'back': Discrete(2),
    'left': Discrete(2),
    'right': Discrete(2),
    'jump': Discrete(2),

    'sneak': Discrete(2),
    'sprint': Discrete(2),
    'swapHands': Discrete(2),

    'attack': Discrete(2),
    'drop': Discrete(2),
    'pickItem': Discrete(2),
    'use': Discrete(2)

    'hotbar.1': Discrete(2),
    'hotbar.2': Discrete(2),
    'hotbar.3': Discrete(2),
    'hotbar.4': Discrete(2),
    'hotbar.5': Discrete(2),
    'hotbar.6': Discrete(2),
    'hotbar.7': Discrete(2),
    'hotbar.8': Discrete(2),
    'hotbar.9': Discrete(2),

    'inventory': Discrete(2),
    'camera': Box(low=-180.0, high=180.0, shape=(2,), dtype=float32),

    'ESC': Discrete(2),
})
```

`camera` is the relative movement of the viewpoint in degrees.

### Observation Space

```
Dict({
    'pov': Box(low=0, high=255, shape=(480, 854, 3), dtype=uint8)
})
```

`pov` is a numpy array of the specified size. You can set the frame size when initializing the environment.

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


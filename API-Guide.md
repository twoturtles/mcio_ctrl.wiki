## Overview

* Please read [Getting Started](Getting-Started) section for background.

## Agent API

### High-level usage

The MCio mod provides a foundational interface to Minecraft. This opens up the possibility of creating many different types of gym environments, with customizable actions and observation spaces. The current Gym environment serves as a prototype to guide the development of the foundational API components. At this point I believe it covers much of the MineRL v1.0 functionality.

* [mcio_env.py](../blob/main/mcio_remote/mcio_env/envs/mcio_env.py) provides a Gym environment for Minecraft. See [tutorial.py](../blob/main/examples/tutorial.py) and [tutorial_classic.py](../blob/main/examples/tutorial_classic.py) for simple working examples.

#### Action Space
```
{
    'cursor_pos_rel': Box(-1000.0, 1000.0, (2,), float32),
    'keys': {
        'W': Discrete(2),
        'A': Discrete(2),
        'S': Discrete(2),
        'D': Discrete(2),
        'E': Discrete(2),
        'L_SHIFT': Discrete(2),
        'SPACE': Discrete(2),
    },
    'mouse_buttons': {
        'LEFT': Discrete(2),
        'RIGHT': Discrete(2)
    }
}
```

### Lower-level usage

* Use **controller.py** to connect to Minecraft.
  * Use **ControllerSync** for interacting with Minecraft when it is in ***sync mode***
  * Use **ControllerAsync** for interacting with Minecraft when it is in ***async mode***

  > Note: While both controllers will work in either mode, they're optimized for their respective modes.

* **network.py** shows the packet definitions for Actions and Observations. A gym environment may expose only a subset of these.

* **ImageStreamGui** in **gui.py** provides a simple interface for displaying frames received via observations.
  * gym_lite.py has a good, simple example of using ImageStreamGui
  * examples/mcio_gui.py has a more complicated example that includes capturing keyboard and mouse actions

## Management API

* Minecraft Installer
* Minecraft Launcher
* Instance Management
* World generation and management


## Example scripts


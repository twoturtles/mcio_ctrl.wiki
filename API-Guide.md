## Overview

* Please read [Getting Started](Getting-Started) section for background.

## Agent API

### High-level usage

The MCio mod provides a foundational interface to Minecraft. This opens up the possibility of creating many different types of gym environments, with customizable actions and observation spaces. The current environment serves as a prototype to guide the development of the foundational API components. At this point I believe it covers much of the MineRL v1.0 functionality.

* [mcio_env.py](../blob/main/mcio_remote/envs/mcio_env.py) provides a Gym environment for Minecraft. See [tutorial.py](../../mcio_remote/blob/main/examples/tutorial.py) and [tutorial_classic.py](../blob/main/examples/tutorial_classic.py) for simple working examples.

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


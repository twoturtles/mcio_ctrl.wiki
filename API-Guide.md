TODO

## Overview

* Please read about MCIO_MODE in [Getting Started](Getting-Started)

### High-level usage

* **mcio_env.py** provides a Gym-compatible environment for Minecraft. See **examples/tutorial.py** for a working example.

### Lower-level usage

* Use **controller.py** to connect to Minecraft.
  * Use **ControllerSync** for synchronous mode (recommended)
  * Use **ControllerAsync** for asynchronous mode (recommended)
  > Note: While both controllers will work in either mode, they're optimized for their respective modes.

* **network.py** shows the packet definitions for Actions and Observations. A gym environment may expose only a subset of these.

* **ImageStreamGui** in **gui.py** provides a simple interface for displaying frames received via observations.
  * gym_lite.py has a good, simple example of using ImageStreamGui
  * examples/mcio_gui.py has a more complicated example that includes capturing keyboard and mouse actions




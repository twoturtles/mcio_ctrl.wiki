TODO

## Overview

* Please read about MCIO_MODE in [Getting Started](Getting-Started)

### High-level usage

* mcio_env.py provides a Gym-compatible environment for Minecraft. See examples/tutorial.py for a working example.

### Lower-level usage

* Use controller.py to connect to Minecraft.
  * Use ControllerSync for synchronous mode (recommended)
  * Use ControllerAsync for asynchronous mode (recommended)
  > Note: While both controllers will work in either mode, they're optimized for their respective modes.


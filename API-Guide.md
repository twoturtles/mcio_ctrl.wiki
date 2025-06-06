# Overview

* Please read [Getting Started](Getting-Started) section for background.
* The `mcio_ctrl` API provides two main functionalities. First is the [[Agent-API]] for controlling Minecraft through the MCio mod. The second is a [[Management-API]] for installing, launching and managing Minecraft instances.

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


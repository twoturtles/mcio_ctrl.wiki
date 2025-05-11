# Getting Started with MCio

This guide will help you get started with using MCio after installation.

## Overview

There are two components to the MCio project.
* **MCio** is a [Fabric](https://fabricmc.net/) mod that runs within Minecraft Java Edition. It provides a network interface into Minecraft for sending and receiving actions (mouse/keyboard) and observations (frames, game state).
* **mcio_ctrl** is a Python package that provides a [Gymnasium](https://gymnasium.farama.org/) environment for interacting with MCio / Minecraft. mcio_ctrl also provides other APIs for installing Minecraft instances, creating and saving worlds, launching Minecraft, and a lower-level API used by the gym environment for interacting with Minecraft.

## MCio overview

MCio is the Minecraft Mod that adds features for controlling Minecraft over the network. It has two modes of operations (`MCIO_MODE`)

  * **SYNC** mode is what you will likely want to use for RL training. It provides the *step* semantics of a typical gym interface. That is, Minecraft will pause while it waits for an action. Once the action is received, Minecraft will process it (one game tick) and send back an observation. Then it waits for the next action. The Minecraft tick timers are disabled, so the number of steps per second is only limited by hardware.

  * **ASYNC** mode is equivalent to how a human would play Minecraft. The world keeps moving and generating observations, even if the agent takes no actions. The rate of the observations is controlled by the Minecraft game loop which goes at 20 ticks per second (TPS). In this mode, a human player can also connect to the LAN game to play alongside the agent.
    > Note: The mcio_ctrl API queues only the most recent observation. So if your agent runs slower than 20 TPS, observations will automatically be dropped.

The mode is passed into Minecraft via environment variable. `mcio_ctrl` also provides an API for controlling this.

## mcio_ctrl overview

The `mcio_ctrl` Python package provides the API that an agent will use to interact with Minecraft. It also provides utility APIs to manage Minecraft instances and worlds.

Along with the package, the `mcio` command is also added. This is a CLI frontend to the package that provides commands for installing, launching and managing Minecraft instances and worlds.


### Agent Features

TODO - See [[API-Guide]]


### Utility Features

At a high level, the utility APIs of mcio_ctrl allow Minecraft instance and world management. In the background, mcio_ctrl stores everything under a single (configurable) directory (```~/.mcio/``` by default). This directory is referred to as the ```mcio_dir``` in code and the mcio command. 


```
ls ~/.mcio
instances     mcio.yaml     servers       world_storage
```

* ```instances``` is where Minecraft installations go. You can have multiple installations; each will be in a directory under instances. Each installation includes its own configuration, java runtime, and worlds.

* ```mcio.yaml``` contains configuration that is saved as you install instances and create and move worlds. The API and mcio command will automatically update this.

* ```servers``` contains installations of the stand-alone Minecraft server from Mojang. This is automatically installed and used by the world generation API. They are only used for world generation.

* ```world_storage``` in a central repository for Minecraft worlds. After generation, the world is saved here. You can use the mcio command or API to copy worlds between storage and Minecraft instances. This way you can preserve a world with a certain setup in world_storage, and copy it over to an instance to start a fresh session.

## Next Steps
- Review the [[API-Guide]]
- Check out [example scripts](../tree/main/examples) in the mcio_ctrl repository

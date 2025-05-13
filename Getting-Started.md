# Getting Started with MCio

This guide will help you get started with using MCio after installation.

## Overview

There are two components to the MCio project.
* **MCio** is a [Fabric](https://fabricmc.net/) mod that runs within Minecraft Java Edition. It provides a network interface into Minecraft for sending and receiving actions (mouse/keyboard) and observations (frames, game state).
* **mcio_ctrl** is a Python package that provides a [Gymnasium](https://gymnasium.farama.org/) environment for interacting with MCio / Minecraft. mcio_ctrl also provides other APIs for installing Minecraft instances, creating and saving worlds, launching Minecraft, and a lower-level API used by the gym environment for interacting with Minecraft.

In addition, because MCio is built using Fabric, there are numerous mods, resource packs, and shaders available to customize and augment the environment. See [Modrinth](https://modrinth.com/).

## MCio overview

MCio is the Minecraft Mod that adds features for controlling Minecraft over the network. It has two modes of operations (`MCIO_MODE`)

  * **SYNC** mode is what you will likely want to use for RL training. It provides the *step* semantics of a typical gym interface. That is, Minecraft will pause while it waits for an action. Once the action is received, Minecraft will process it (one game tick) and send back an observation. Then it waits for the next action. The Minecraft tick timers are disabled, so the number of steps per second is only limited by hardware.

  * **ASYNC** mode is equivalent to how a human would play Minecraft. The world keeps moving and generating observations, even if the agent takes no actions. The rate of the observations is controlled by the Minecraft game loop which goes at 20 ticks per second (TPS). In this mode, a human player can also connect to the LAN game to play alongside the agent.
    > Note: The mcio_ctrl API queues only the most recent observation. So if your agent runs slower than 20 TPS, observations will automatically be dropped.

The mode is passed into Minecraft via environment variable. `mcio_ctrl` also provides an API for controlling this. See [[MCioConfig]] for more configuration options.

## mcio_ctrl overview

The `mcio_ctrl` Python package provides the API that an agent will use to interact with Minecraft. It also provides utility APIs to manage Minecraft instances and worlds.

Along with the package, the `mcio` command is also added. This is a CLI frontend to the package that provides commands for installing, launching and managing Minecraft instances and worlds.


## Next Steps
- Review the [[API-Guide]]
- Check out [example scripts](../tree/main/examples) in the mcio_ctrl repository

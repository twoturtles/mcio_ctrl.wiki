# Getting Started with MCio

This guide will help you get started with using MCio after installation.

## Overview

There are two components to the MCio project. The first is a Fabric mod, **MCio**, that provides a network interface for agents to receive observations (frames, etc.) and send actions. The second is the **mcio_remote** Python package that provides a [Gymnasium](https://gymnasium.farama.org/) environment for interacting with Minecraft. mcio_remote also provides other APIs for installing Minecraft instances, creating and saving worlds, launching Minecraft, and a lower-level API used by the gym environment for interacting with Minecraft.

## MCio overview

The MCio mod primarily provides a network interface for controlling the player in Minecraft. MCio can run in two modes - **sync** and **async**.

  * **sync** mode is what you will likely want to use for RL training. It provides the *step* semantics of a typical gym interface. That is, Minecraft will pause while it waits for an action. Once the action is received, Minecraft will process it (one game tick) and send back an observation. Then it waits for the next action. The Minecraft tick timers are disabled, so the number of steps per second is only limited by hardware.

  * **async** mode is equivalent to how a human would play Minecraft. The world keeps moving and generating observations, even if you take no actions. The rate of the observations is controlled by the Minecraft game loop which goes at 20 ticks per second (TPS).
    > Note: The mcio_remote API queues only the most recent observation. So if your agent runs slower than 20 TPS, observations will automatically be dropped.

The mode is passed into Minecraft via environment variable. But if you use the launch API or mcio command this will be handled automatically for you. You just specify the mode via the *mcio_mode* argument.

There are a few other minor features that MCio provides. See [[Other-Features]].

## mcio_remote overview

mcio_remote provides several features for Minecraft management and agent interaction.

### Utility Features

mcio_remote provides the Python API that an agent will use to interact with Minecraft. It also provides utility APIs to manage Minecraft instances and worlds.

mcio_remote stores everything under a single (configurable) directory (```~/.mcio/``` by default). This directory is referred to as the ```mcio_dir``` in code and the mcio command. 

```
ls ~/.mcio
instances     mcio.yaml     servers       world_storage
```

* **instances** is where Minecraft installations go. You can have multiple installations; each will be in a directory under instances. Each installation includes its own configuration, java runtime, and worlds.

* **mcio.yaml** contains configuration that is saved as you install instances and create and move worlds. The API and mcio command will automatically update this.

* **servers** contains installations of the stand-alone Minecraft server from Mojang. This is used for world generation.

* **world_storage** in a central repository for Minecraft worlds. After generation, the world is saved here. You can use the mcio command or API to copy worlds between storage and Minecraft instances. This way you can preserve a world with a certain setup in world_storage, and copy it over to an instance to start a fresh session.

### Agent Features

TODO

## Next Steps
- Review the API documentation (coming soon)
- Check out example scripts in the mcio_remote repository

# MCio Documentation

Welcome to the MCio documentation! [MCio](https://modrinth.com/mod/mcio) is a Minecraft mod that provides a network interface for AI agents, allowing programmatic control of the game through simulated keyboard/mouse inputs while providing video frame and state outputs.

If you're thinking this sounds like MineRL, yes. My goal with MCio is to try to provide the same type of interface to Minecraft using modern modding infrastructure.

## Quick Links
- [Installation Guide](Installation)
- [Getting Started](Getting-Started)
- [API Guide](API-Guide)
- [Progress toward 1.0](../issues/1)
- [Build Instructions](Build-Instructions)
- [Related Projects](Related-Projects)

## Key Features

- **Gymnasium Environment**: A synchronous mode that provides a step-based interface compatible with the Gymnasium RL library. The python module includes a Gymnasium 1.0 environment.
- **Real-time Interface**: An asynchronous interface where the game continues regardless of agent action timing.
- **Python Integration**: Comes with a companion Python module ([mcio_remote](https://pypi.org/project/mcio_remote/)) for seamless interaction with the mod, Minecraft instance and world management.
- **Low-Level Interface**: Operates at the pixel/keyboard/mouse level, similar to MineRL.

## Motivation

MCio aims to lower the barrier to entry for Minecraft AI research:

- **Easy Setup**: Skip the Java build process - just install the python module and the rest of the setup is automatic (See [Installation](Installation))
- **Modern Foundation**: Built on Fabric, making it more maintainable for future Minecraft versions
- **Streamlined Development**: Get straight to reinforcement learning without infrastructure hurdles

## Current Status

This is an early release focused on core functionality. While it does not yet match MineRL's extensive feature set, we're actively developing MCio.

See [Issue #1](../../issues/1) for status and the current goals. Feedback welcome!

## Components

### MCio Mod
The [MCio mod](https://github.com/twoturtles/MCio) is the core component that interfaces directly with Minecraft. It provides:
- Network interface to Minecraft
- Simulated keyboard/mouse control input
- Video frame and game state output
- Available on [Modrinth](https://modrinth.com/mod/mcio)

### MCio Remote Python Module
The [mcio_remote](https://github.com/twoturtles/mcio_remote) Python module provides the client-side interface to MCio. This is the primary tool researchers will use to allow their agents to interact with Minecraft.

It is available from [PyPI](https://pypi.org/project/mcio_remote/), as well as ```pip install mcio_remote```.

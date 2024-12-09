# MCio Documentation

Welcome to the MCio documentation! [MCio](https://github.com/twoturtles/MCio) is a Minecraft mod that provides a network interface for AI research, allowing programmatic control of the game through simulated keyboard/mouse inputs while providing video frame and state outputs.

If you're thinking this sounds like MineRL, yes. My goal with MCio is to try to provide the same type of interface to Minecraft using modern modding infrastructure.

## Quick Links
- [Installation Guide](Installation)
- [Getting Started](Getting-Started)
- [Build Instructions](Build-Instructions)
- [API Guide](API-Guide)
- [Related Projects](Related-Projects)

## Key Features

- **Gymnasium Environment**: A synchronous mode that provides a step-based interface compatible with the Gymnasium RL library. The python module includes a Gymnasium 1.0 environment.
- **Real-time Interface**: An asynchronous interface where the game continues regardless of agent action timing.
- **Python Integration**: Comes with a companion Python module ([mcio_remote](https://github.com/twoturtles/mcio_remote)) for seamless interaction with the mod
- **Low-Level Interface**: Operates at the pixel/keyboard/mouse level, similar to MineRL.

## Why Choose MCio?

MCio aims to lower the barrier to entry for Minecraft AI research:

- **Easy Setup**: Skip the Java build process - just install the mod and pip module
- **Modern Foundation**: Built on Fabric, making it more maintainable for future Minecraft versions
- **Streamlined Development**: Get straight to reinforcement learning without infrastructure hurdles

## Current Status

This is an early release focused on core functionality. While it does not yet match MineRL's extensive feature set, we're actively developing MCio. In particular, currently there is no automatic world creation. I hope to add those types of features in a separate repo, keeping the core MCio as simple as possible We welcome feedback from MineRL users on features they'd need for potential migration.

## Getting Started

- Documentation: Visit our [Wiki](https://github.com/twoturtles/mcio_remote/wiki) for up to date documentation
- Mod: [MCio](https://github.com/twoturtles/MCio)
- Python Module: [mcio_remote](https://github.com/twoturtles/mcio_remote)


## Components

### MCio Mod
The [MCio mod](https://github.com/twoturtles/MCio) is the core component that interfaces directly with Minecraft. It provides:
- Network interface to Minecraft
- Simulated keyboard/mouse control input
- Video frame output
- Game state information

### MCio Remote Python Module
The [mcio_remote](https://github.com/twoturtles/mcio_remote) Python module provides the client-side interface to MCio. This is the primary tool researchers will use to allow their agents to interact with Minecraft.

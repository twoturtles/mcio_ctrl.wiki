# MCio Documentation

Welcome to the MCio documentation! MCio is a Minecraft mod that provides a network interface for AI research, allowing programmatic control of the game through simulated keyboard/mouse inputs while providing video frame and state outputs.

If you're thinking this sounds like MineRL, yes. My goal with MCio is to try to provide the same type of interface to Minecraft using modern modding infrastructure.

## Quick Links
- [Installation Guide](Installation)
- [Getting Started](Getting-Started)
- [Build Instructions](Build-Instructions)
- [API Guide](API-Guide)
- [Related Projects](Related-Projects)

## Components

### MCio Mod
The [MCio mod](https://github.com/twoturtles/MCio) is the core component that interfaces directly with Minecraft. It provides:
- Network interface to Minecraft
- Simulated keyboard/mouse control input
- Video frame output
- Game state information

### MCio Remote Python Module
The [mcio_remote](https://github.com/twoturtles/mcio_remote) Python module provides the client-side interface to MCio. This is the primary tool researchers will use to allow their agents to interact with Minecraft.

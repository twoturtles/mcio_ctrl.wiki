# MCio Documentation

### [MCio mod](https://github.com/twoturtles/MCio) | [mcio_ctrl](https://github.com/twoturtles/mcio_ctrl) | [Documentation](https://github.com/twoturtles/mcio_ctrl/wiki) | [Discord](https://discord.gg/vaFEBynG)

Welcome to the MCio documentation! [MCio](https://modrinth.com/mod/mcio) is a Minecraft mod that provides a network interface for AI agents, allowing programmatic control of the game through simulated keyboard/mouse inputs while providing video frame and state outputs.

### Feedback and questions are welcome!

## Quick Links
- [Installation Guide](Installation)
- [Getting Started](Getting-Started)
- [API Guide](API-Guide)
- [Build Instructions](Build-Instructions)
- [Related Projects](Related-Projects)

## Key Features

* **Modern, Extensible Design:** Built using modern tooling for easier support and rapid updates to newer Minecraft versions.
* **Mod Compatibility:** Seamlessly integrates with performance-enhancing mods like Sodium to significantly boost training speeds.
* **Customizable Environment:** Supports resource packs, mods, and shaders for varying the appearance and textures in Minecraft, enabling diverse training scenarios.
* **Rapid Development Cycle:** Quickly start, connect, and reconnect AI agents without needing to restart Minecraft, streamlining experimentation and debugging.
* **Clear, Defined Interface:** Uses a well-structured and decoupled protocol, simplifying integration with external systems and agents.
* **Companion Python Library:** Comes with a comprehensive Python library (`mcio_ctrl`) that facilitates quick and intuitive interfacing with the mod.
* **Synchronous Mode:** Optimized for high-speed AI training, allowing fast and efficient simulations.
* **Asynchronous Mode:** Ideal for real-time interaction and play, allowing humans and AI agents to simultaneously engage within the same Minecraft environment.
* **Headless Support:** Easily run Minecraft in headless mode with GPU acceleration, facilitating efficient, remote, and automated AI training setups.

### Motivation

I believe Minecraft strikes a unique balance between the (relative) simplicity of [ALE](https://ale.farama.org/environments/) and the real-world complexity of robotics. It’s open-ended, supports arbitrarily complex tasks, and operates on long time horizons—making it an ideal platform for developing and studying advanced AI agents.

My goal isn’t just to build an agent that can efficiently gather resources or complete tasks. I want to create something closer to a human-level assistant or companion—an agent that values aesthetics as well as utility. For example, it shouldn’t leave floating trees or create chaotic landscapes; it should make the world beautiful.

While many current projects focus on controlling Minecraft via APIs and large language models, I’m interested in a different challenge: building an embodied agent that learns through vision and interaction, much like a person would. I built MCio as a solid foundation for my own work; I hope others will find MCio useful as well.

## Components

### MCio Mod
The [MCio mod](https://github.com/twoturtles/MCio) is the core component that interfaces directly with Minecraft. It provides:
- Network interface to Minecraft
- Simulated keyboard/mouse control input
- Video frame and game state output
- Available on [Modrinth](https://modrinth.com/mod/mcio)

### `mcio_ctrl` Python Module
The [mcio_ctrl](https://github.com/twoturtles/mcio_ctrl) Python module provides the client-side interface to MCio. This is the primary tool researchers will use to allow their agents to interact with Minecraft.

It is available from [PyPI](https://pypi.org/project/mcio_ctrl/), as well as ```pip install mcio_ctrl```.

# Getting Started with MCio

This guide will help you get started with using MCio after installation.

## Quickstart - TODO
* Start Minecraft in async mode
* Use mcio_gui.py to play Minecraft through the agent interface

## Launching Minecraft with MCio

MCio suppofts two operating modes set via environment variable, **sync** and **async**. For the demo we'll use async.
> Note: **Sync** mode is like a normal RL environment. Minecraft waits for an action, then generates an observation. It will go faster than real-time if you send actions that fast. For RL training you'll probably want to use sync mode.

> **Async** mode is like playing regular Minecraft. The world keeps moving even if you don't generate actions. Async mode is helpful during setup when you're testing that everythiing is working properly.

Note: in synchronous mode Minecraft will appear frozen as it waits for actions from the agent.


### Asynchronous Mode
```bash
# In Prism directory
MCIO_MODE=async ./prismlauncher -d prism_data --launch MCioInstance --world MCioWorld
```

## Using mcio_remote

The mcio_remote Python module provides a simple interface to interact with Minecraft. Here's how to use the included GUI example:

```bash
# Activate your Python environment with mcio_remote installed
# Or use hatch shell if you prefer

# Run the GUI example
python examples/mcio_gui.py

# Press 'q' in the GUI window to exit
```
If all is working, in the demo you should see a window that mirrors the Minecraft window. The actions (mouse/keyboard) you take while this window is focused are sent to minecraft via MCio, and the updated observation (frame) is returned to the demo gui.

## Next Steps
- Review the API documentation (coming soon)
- Check out example scripts in the mcio_remote repository

## Troubleshooting
If you encounter issues:
- Verify Minecraft is running with MCio mod properly installed. You can check the Minecraft logs in prism_data/instances/MCioInstance/minecraft/logs/latest.log. 
- You should see things like
```
Client Started mode=ASYNC 
ObservationsSent per-second=20.0
ServerTicks per-second=20.0
```

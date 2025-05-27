# Headless + GPU

Headless operation including GPU support on Linux is quite easy. The two main requirements are using **xvfb** and the **__GLX_VENDOR_LIBRARY_NAME** environment variable.

## Setup

```
sudo apt install xvfb
```

## Running

From the CLI:

```
MCIO_MODE=sync MCIO_HIDE_WINDOW=true __GLX_VENDOR_LIBRARY_NAME=nvidia xvfb-run mcio inst launch DemoInstance -w DemoWorld
```

From code:
```
from mcio_ctrl import types
from mcio_ctrl.envs import mcio_env

# The gpu_lib option sets __GLX_VENDOR_LIBRARY_NAME
opts = types.RunOptions(mcio_mode=types.MCioMode.SYNC, hide_window=True, gpu_lib="nvidia")
env = mcio_env.MCioEnv(opts)
```

I've only used `nvidia`, but `amd` and `mesa` are also valid options for the library name where applicable.

## Remote viewing - Open to LAN over SSH

This is easiest and most performant way to check in on an agent in realtime. It uses Minecraft's Open to LAN feature over an ssh tunnel.

### Step 1 - Start an agent with Open to LAN enabled.
* This uses the CLI option MCIO_OPEN_TO_LAN, but you can also enable it via RunOptions in code.
* Additional LAN options are:
  *  MCIO_OPEN_TO_LAN_PORT to select the listen port (Defaults to 12001)
  *  MCIO_OPEN_TO_LAN_MODE to set the initial game mode for LAN players (Defaults to spectator)
```
MCIO_OPEN_TO_LAN=true __GLX_VENDOR_LIBRARY_NAME=nvidia xvfb-run python run_vpt.py --steps 1000000000
```

### Step 2 - Open and SSH tunnel to the host running the agent. This forwards the local port 12001 to port 12001 on the remote host.
```
ssh -L 12001:localhost:12001 <remote-host>
```

### Step 3 - Connect using a local Minecraft instance. Add the local endpoint of the ssh tunnel as the server address - localhost:12001
![Add Server](images/add_server.png)

## Remote viewing - VNC

You can use VNC to view the headless desktop if needed.
However, Minecraft’s CURSOR_DISABLED mode isn’t supported in VNC, so you won’t be able to control the game this way.

```
ssh -L 5900:localhost:5900 <remote-host>
sudo apt install x11vnc
# Run in tmux windows
Xvfb :1 -screen 0 1280x720x24
x11vnc -display :1 -nopw -listen localhost -xkb
```

```
export DISPLAY=:1
export __GLX_VENDOR_LIBRARY_NAME=nvidia
mcio inst launch DemoInstance -w DemoWorld
```

Connect via tigervnc, for example.

## Remote Viewing - Frames over SSH

You can use SSH port forwarding to view a remote Minecraft instance locally using the `mcio gui` tool.  
(Note: MCio currently supports only one client connection at a time, so this won't allow simultaneous viewing of a running agent. That feature could be added with minimal effort.)

### Step 1: Set up port forwarding (run on **localhost**)
```bash
ssh -L 4001:localhost:4001 -L 8001:localhost:8001 <remote-host>
```

### Step 2: Launch Minecraft remotely (run on remote host)

```bash
__GLX_VENDOR_LIBRARY_NAME=nvidia MCIO_ASYNC_OBSERVATION_TRIGGER=tick \
  xvfb-run mcio inst launch DemoInstance -w DemoWorld
```

Setting MCIO_ASYNC_OBSERVATION_TRIGGER=tick reduces the observation rate to 20 per second (1 per game tick),
which works better over SSH compared to the default frame-based setting.

### Step 3: Start the GUI locally (run on localhost)

```bash
mcio gui
```

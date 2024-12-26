## Overview

* Please read [Getting Started](Getting-Started) section for background.

## Agent API

### High-level usage

The MCio mod provides a foundational interface to Minecraft. This opens up the possibility of creating many different types of gym environments, with customizable actions and observation spaces. The current Gym environment serves as a prototype to guide the development of the foundational API components. At this point I believe it covers much of the MineRL v1.0 functionality.

* [mcio_env.py](../blob/main/mcio_remote/mcio_env/envs/mcio_env.py) provides a Gym environment for Minecraft. See [tutorial.py](../blob/main/examples/tutorial.py) and [tutorial_classic.py](../blob/main/examples/tutorial_classic.py) for simple working examples.

#### Action Space
```
{
    'cursor_pos_rel': Box(-1000.0, 1000.0, (2,), float32),
    'keys': {
        'W': Discrete(2),
        'A': Discrete(2),
        'S': Discrete(2),
        'D': Discrete(2),
        'E': Discrete(2),
        'L_SHIFT': Discrete(2),
        'SPACE': Discrete(2),
    },
    'mouse_buttons': {
        'LEFT': Discrete(2),
        'RIGHT': Discrete(2)
    }
}
```

cursor_pos_rel is the relative movement of the mouse, which corresponds with a change in the player's viewpoint.

#### Observation Space

```
{
   'frame': Box(0, 255, (480, 640, 3), uint8),
   'player_pitch': Box(-90.0, 90.0, (1,), float32),
   'player_pos': Box(-inf, inf, (3,), float32), 
   'player_yaw': Box(-180.0, 180.0, (1,), float32)
}
```

frame is a numpy array of the specified size. You can set the frame size when initializing the environment (TODO).


> Note: The action and observation spaces provided by MCio have other entries, but these are the ones exposed by this environment.


### Lower-level usage

This is an overview of what is available in the API. There is a fair amount of documentation within the code. And, everything has type hints.

`from mcio_remote import...`

`controller` - Handles the connection to Minecraft.
  * Use **ControllerSync** for interacting with Minecraft when it is in ***sync mode***
  * Use **ControllerAsync** for interacting with Minecraft when it is in ***async mode***

  * `__init__()` establishes the connection. Use `send_action()` and `recv_observation()` for communication with Minecraft.

  > Note: While both controllers will work in either mode, they're optimized for their respective modes.

* `network` - Provides the packet definitions for Actions and Observations. A gym environment may expose only a subset of these. The protocol is versioned to allow future expansion.
  * The key and mouse button definitions are in the `glfw` package installed as a dependency of mcio_remote. These are the same definitions that Minecraft uses, so you can send any key / button / combination you want. For example, to jump you would add the tuple `(glfw.KEY_SPACE, glfw.PRESS)` to the `action.keys` list.
    > Note: there is one oddity with the key and mouse button actions at this level. Minecraft considers a key/button pressed until it receives a `glfw.RELEASE` for that key/button. This means that if you send jump in one action, the agent will keep jumping until you send a release. Here are two ways to handle this: 1) track PRESS actions in a `set`, and when sending a packet add a RELEASE for every item in the set that is not currently pressed, then remove that key from the set (this is how mcio_env handles in). 2) Just send all keys you might use as RELEASE unless they are pressed.

* `gui` - The `ImageStreamGui` class provides a simple interface for displaying frames received via observations. Within the Gym environment, this is used to provide render_mode="human".
  * [gym_lite.py](../blob/main/mcio_remote/gym_lite.py) has a simple example of using ImageStreamGui
  * [mcio_gui.py](../blob/main/mcio_remote/mcio_gui.py) has a more complicated example that includes capturing keyboard and mouse actions

## Management API

TODO
* `instance.py` - Installer`, `Launcher`, `InstanceManager`
* `world.py` - World creation, copying, deleting
* `config.py` - Used internally. Probably not needed by users.
* `server.py` - Used internally for world creation. Probably not needed for users.
* `util.py` - OptionsTxt


## Example scripts


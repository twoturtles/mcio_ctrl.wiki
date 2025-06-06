# Agent API

* Gymnasium Environments (`mcio_ctrl/envs/`)
  * `minerl_env.py` - Compatible with the MineRL 1.0 action / observation spaces
  * `mcio_env.py` - Another simple environment. Exposes more features than MineRL env.
  * `base_env.py` - Environment base class. Simplifies custom environment creation.
* `controller.py` - Lower level connection to MCio. Used by the Gym Envs.
* `network.py` - Protocol definitions and socket handling. Used by controller.py.

## High-level usage

The MCio mod provides a low-level interface to Minecraft. This opens up the possibility of creating many different types of gym environments, with customizable actions and observation spaces.

Along with the action space, there are various control functions available. In particular, you can send [Minecraft commands](https://minecraft.fandom.com/wiki/Commands) (`summon`, `teleport`, `time`, `weather`, etc.) to set up the environment within Minecraft. 

When the menu or inventory are open in Minecraft, a white arrow rendered at the cursor location. The default cursor is the one used in the MineRL project.

### There are two sample environments.

## 1) [MCioEnv](../blob/main/mcio_ctrl/envs/mcio_env.py)

This environment mimics the normal Minecraft controls and contains some addional state beyond the frame in the observation space.

See [tutorial.py](../blob/main/examples/tutorial.py) for a simple working example.

### Action Space
```
Dict({
    'W': Discrete(2),
    'A': Discrete(2),
    'S': Discrete(2),
    'D': Discrete(2),
    'SPACE': Discrete(2),
    'E': Discrete(2),
    'F': Discrete(2),
    'Q': Discrete(2),
    'LEFT_CONTROL': Discrete(2),
    'LEFT_SHIFT': Discrete(2),

    '1': Discrete(2),
    '2': Discrete(2),
    '3': Discrete(2),
    '4': Discrete(2),
    '5': Discrete(2),
    '6': Discrete(2),
    '7': Discrete(2),
    '8': Discrete(2),
    '9': Discrete(2),

    'LEFT_BUTTON': Discrete(2),
    'MIDDLE_BUTTON': Discrete(2),
    'RIGHT_BUTTON': Discrete(2),

    'cursor_delta': Box(low=-1200, high=1200, shape=(2,), dtype=int32)
})
```

`cursor_delta` is the relative movement of the mouse in pixels, which corresponds with a change in the player's viewpoint or cursor movement in the inventory.

### Observation Space

```
Dict({
    'frame': Box(low=0, high=255, shape=(480, 854, 3), dtype=uint8),
    'pos': Box(low=-inf, high=inf, shape=(3,), dtype=float32),
    'pitch': Box(low=-90.0, high=90.0, shape=(1,), dtype=float32),
    'yaw': Box(low=-180.0, high=180.0, shape=(1,), dtype=float32)
})
```

`frame` is a numpy array of the specified size. You can set the frame size when initializing the environment.

> Note: The raw action and observation spaces provided by MCio have other entries, but these are the ones exposed by this environment.

## 2) [MinerlEnv](../blob/main/mcio_ctrl/envs/minerl_env.py)

This environment is compatible with the [MineRL 1.0](https://github.com/minerllabs/minerl) action and observation [spaces](https://minerl.readthedocs.io/en/latest/environments/index.html). Hopefully this makes it easy to test MineRL agents on MCio.

See [minerl_tutorial.py](../blob/main/examples/minerl_tutorial.py) for a simple working example.

### Action Space
```
Dict({
    'forward': Discrete(2),
    'back': Discrete(2),
    'left': Discrete(2),
    'right': Discrete(2),
    'jump': Discrete(2),

    'sneak': Discrete(2),
    'sprint': Discrete(2),
    'swapHands': Discrete(2),

    'attack': Discrete(2),
    'drop': Discrete(2),
    'pickItem': Discrete(2),
    'use': Discrete(2)

    'hotbar.1': Discrete(2),
    'hotbar.2': Discrete(2),
    'hotbar.3': Discrete(2),
    'hotbar.4': Discrete(2),
    'hotbar.5': Discrete(2),
    'hotbar.6': Discrete(2),
    'hotbar.7': Discrete(2),
    'hotbar.8': Discrete(2),
    'hotbar.9': Discrete(2),

    'inventory': Discrete(2),
    'camera': Box(low=-180.0, high=180.0, shape=(2,), dtype=float32),

    'ESC': Discrete(2),
})
```

`camera` is the relative movement of the viewpoint in degrees.

### Observation Space

```
Dict({
    'pov': Box(low=0, high=255, shape=(480, 854, 3), dtype=uint8)
})
```

`pov` is a numpy array of the specified size. You can set the frame size when initializing the environment.

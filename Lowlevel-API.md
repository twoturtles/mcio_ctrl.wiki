### Todo


## `controller.py`
Lower level connection to MCio. Used by the Gym Envs.

## `network.py`
Protocol definitions and socket handling. Used by controller.py.

```python
# Action packets sent by the agent to MCio
class ActionPacket:
    ## Control ##
    version: int = MCIO_PROTOCOL_VERSION
    sequence: int = (
        0  # sequence number. This will be automatically set by send_action in Controller.
    )
    commands: list[str] = field(
        default_factory=list
    )  # Server commands to execute (teleport, time set, etc.). Do not include the /
    clear_input: bool = False  # Clear all previous key/button presses
    stop: bool = False  # Tell Minecraft to exit

    ## Action ##

    # Key / mouse button input
    # Each input entry contains the type (key/mouse button), glfw code and action (press/release)
    inputs: list[types.InputEvent] = field(default_factory=list)

    # List of (x, y) pairs. Using a list for consistency
    cursor_pos: list[tuple[float, float]] = field(default_factory=list)
```

```python
# Observation packets received from MCio
class ObservationPacket:
    ## Control ##
    version: int = MCIO_PROTOCOL_VERSION
    sequence: int = 0
    mode: types.MCioMode = types.MCioMode.OFF
    last_action_sequence: int = (
        0  # This is the last action sequence processed by Minecraft before this observation was generated
    )
    frame_sequence: int = 0  # Frame number since Minecraft started

    ## Observation ##
    frame: bytes = field(repr=False, default=b"")  # Exclude the frame from repr output.
    frame_width: int = 0
    frame_height: int = 0
    frame_type: types.FrameType = types.FrameType.RAW
    cursor_mode: int = (
        glfw.CURSOR_NORMAL
    )  # Either glfw.CURSOR_NORMAL (212993) or glfw.CURSOR_DISABLED (212995)
    cursor_pos: tuple[float, float] = field(default=(0, 0))  # x, y
    health: float = 0.0
    # Minecraft uses float player positions. This indicates the position within the block.
    player_pos: tuple[float, float, float] = field(default=(0.0, 0.0, 0.0))
    player_pitch: float = 0
    player_yaw: float = 0
    inventory_main: list[types.InventorySlot] = field(default_factory=list)
    inventory_armor: list[types.InventorySlot] = field(default_factory=list)
    inventory_offhand: list[types.InventorySlot] = field(default_factory=list)

    options: list[types.Option] = field(default_factory=list)
```

## `types.py`
So many types

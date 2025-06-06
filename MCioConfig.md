# MCio Configuration Options

The following options configure the behavior of the MCio mod and are passed to Minecraft as environment variables (e.g., `MCIO_MODE=SYNC`). They control aspects such as mode selection, display settings, and performance tuning.

The `mcio_ctrl` API provides arguments to set these options programatically when launching Minecraft. See `RunOptions` in [`types.py`](../tree/main/mcio_ctrl/types.py).

If you're using the `mcio` command to launch Minecraft, pass in the options via environment variable.
```
MCIO_HIDE_WINDOW=true MCIO_MODE=sync mcio inst launch DemoInstance -w DemoWorld
```

The `mcio` command also provides a way to get MCio / Minecraft to print out the argument help.

```
mcio inst launch DemoInstance --mcio-help
```

```
MCio Configuration Options
==========================
These can be set by environment variable (MCIO_MODE=SYNC) or
Java system property (-DMCIO_MODE=SYNC)

General Options:
  MCIO_HELP                      [boolean] Default: false
    Show this help message and exit

  MCIO_MODE                      [OFF, SYNC, ASYNC] Default: ASYNC
    Set the operation mode

Communication Options:
  MCIO_OBSERVATION_PORT          [int] Default: 8001
    Port for sending observations

  MCIO_ACTION_PORT               [int] Default: 4001
    Port for receiving actions

  MCIO_OPEN_TO_LAN               [boolean] Default: false
    Enable LAN multiplayer

  MCIO_OPEN_TO_LAN_PORT          [int] Default: 12001
    Server listen port

  MCIO_OPEN_TO_LAN_MODE          [SURVIVAL, CREATIVE, ADVENTURE, SPECTATOR] Default: SPECTATOR
    Initial multiplayer mode

Display Options:
  MCIO_HIDE_WINDOW               [boolean] Default: false
    Hide the Minecraft window

  MCIO_DO_RETINA_HACK            [boolean] Default: true
    Disable retina double resolution

Performance Options:
  MCIO_UNLIMITED_FPS             [boolean] Default: SYNC=true, ASYNC=false
    Disable Minecraft FPS limiting
    Note: default depends on MCIO_MODE setting

  __GLX_VENDOR_LIBRARY_NAME      [nvidia, amd, mesa]
    Use to enable a gpu in headless mode on Linux.

  MCIO_PRELOAD_CHUNKS           [boolean] Default: true
    Pre-load the initial chunks around the player.
    Only applies in SYNC mode.

  MCIO_SYNC_SPEED_TEST           [boolean] Default: false
    Enable sync mode speed testing

Other Options:
  MCIO_SKIN                      [int] Default: 15
    Skin selection

  MCIO_STATS_RESET               [boolean] Default: true
    Reset all stats to zero on player connect.
    This is done by skipping the stats json load.

  MCIO_HELP_SKINS                [boolean] Default: false
    List the default skins and exit

  MCIO_HELP_STATS                [boolean] Default: false
    Generate a sample stats file containing all possible stat entries, then exit
    The player must enter a world to trigger the generation

Advanced Options:
  MCIO_ASYNC_OBSERVATION_TRIGGER [TICK, FRAME] Default: FRAME
    Trigger method for async observations

  MCIO_EXP1                      [boolean] Default: false
    Enable experimental feature 1

  MCIO_FRAME_TYPE                [RAW] Default: RAW
    Set the frame type format
```

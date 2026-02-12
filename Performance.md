Here are some initial benchmarks to give an idea of performance.

### Benchmarks (Steps per Second)

| System                  | Configuration      | MCio + Sodium | MCio Only | MineRL |
|-------------------------|--------------------|---------------|-----------|--------|
| **Apple M3 Max**        | GPU (Metal)        | 264.7         | 173.0     | 67.9   |
| **g4dn.2xlarge**        | NVIDIA T4 GPU      | 151.8         | 55.1      | 41.2   |
| **g4dn.2xlarge**        | CPU only           | 10.3          | 8.8       | 11.2   |
| **m7i.2xlarge**         | CPU only           | 19.9          | 15.9      | 22.1   |

  > Note: Real-time in Minecraft is 20 steps/second

#### Benchmark Method

* The scripts used to collect the data are in [extras](../tree/main/extras)
    * [mcio_speed_test.py](../blob/main/extras/mcio_speed_test.py)
    * [minerl_speed_test.py](../blob/main/extras/minerl_speed_test.py)
* The scripts have the player spin slowly in a circle for a number of steps and measure the performance
* Default settings are used for Minecraft / Sodium / MineRL
* The frame size is 640x360 (MineRL default)
* The results are averaged over several runs of 3000 steps each (the MineRL env terminates at 3000)

### Performance tips

* Use [Sodium](https://modrinth.com/mod/sodium) with MCio.
    > The `mcio` CLI can install it for you, e.g.:
    ```mcio inst mod MyInstance sodium```
* For headless, set `gpu_lib` / `__GLX_VENDOR_LIBRARY_NAME`. See [[Headless]].
* Use smaller frame sizes
* Try changing the Minecraft and Sodium performance options

There are many optimization opportunities. Expect performance to improve further as MCio continues to evolve.

### Cost Efficiency (MCio + Sodium)

Estimated number of steps per $1 of compute:

| Instance         | Price/hr     | Steps/sec | Steps per $1 |
|------------------|--------------|-----------|---------------|
| g4dn.2xlarge     | $0.7520      | 151.8     | 726,702       |
| m7i.2xlarge      | $0.4032      | 19.9      | 177,679       |

_Computed as:_
`Steps per $1 = (3600 × steps/sec) ÷ price/hr`

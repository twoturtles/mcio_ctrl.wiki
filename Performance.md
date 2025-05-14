Here are some initial benchmarks to give an idea of performance.

### Benchmarks (Steps per Second)

| System                  | Configuration      | MCio + Sodium | MCio Only | MineRL |
|-------------------------|--------------------|---------------|-----------|--------|
| **Apple M3 Max**        | GPU (Metal)        | 264.7         | 173.0     | 67.9   |
| **g4dn.2xlarge**        | NVIDIA T4 GPU      | 151.8         | 55.1      | 41.2   |
| **g4dn.2xlarge**        | CPU only           | 10.3          | 8.8       | 11.2   |
| **m7i.2xlarge**         | CPU only           | 19.9          | 15.9      | 22.1   |


### Performance tips

* Use [Sodium](https://modrinth.com/mod/sodium) with MCio.
    > The `mcio` command has an option to install mods for you, e.g.:
    ```mcio inst mod MyInstance sodium```
* For headless, set `gpu_lib` / `__GLX_VENDOR_LIBRARY_NAME`. See [[Headless]].
* Use smaller frame sizes
* Try changing the Minecraft and Sodium performance options

There are many optimization opportunities. Expect performance to improve further as MCio continues to evolve.

### Cost (MCio + Sodium)

* g4dn.2xlarge ($0.7520/hr) = 726,702 steps per $1
* m7i.2xlarg ($0.4032/hr) = 177,679 steps per $1

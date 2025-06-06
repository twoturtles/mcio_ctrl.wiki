Minecraft keeps track of many player stats — over 8000 in 9 categories. These stats are cached in the gymnasium environment and updated at every step. By default the stats are cleared at the start of every session. You can control this with the MCIO_STATS_RESET option (see [[MCioConfig]]).


```python
# Sample env.stats_cache
{'minecraft:custom': {'minecraft:damage_dealt': 10,
                      'minecraft:damage_taken': 20,
                      'minecraft:drop': 3,
                      'minecraft:fall_one_cm': 964,
                      'minecraft:jump': 15,
                      'minecraft:play_time': 3479,
                      'minecraft:walk_one_cm': 7016},
 'minecraft:dropped': {'minecraft:dirt': 3},
 'minecraft:mined': {'minecraft:birch_log': 3,
                     'minecraft:grass_block': 9,
                     'minecraft:sand': 2,
                     'minecraft:short_grass': 1},
 'minecraft:picked_up': {'minecraft:birch_log': 3,
                         'minecraft:dirt': 8,
                         'minecraft:sand': 2},
 'minecraft:used': {'minecraft:dirt': 2}}
```

> Note: The summary stats shown on the Statistics > General page are in the minecraft:custom category.


You can use MCio to generate a full list of the stat ids.

```MCIO_HELP_STATS=true mcio inst launch DemoInstance```

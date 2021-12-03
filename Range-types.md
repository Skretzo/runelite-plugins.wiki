# Overview of range types
| Name | Official | Default value | Origin | Info |
|------|:--------:|:-------------:|:------:|------|
| [Aggression range](#aggression-range) | ❌ No<sup>[1](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | 7 + 1 | Spawn point | `max range + attack range`. |
| [Attack range](#attack-range) | ✔️ Yes<sup>[1](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | 1 | Current NPC position<sup>[1](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | Maximum value of 10.<br>Uses [Manhattan distance](https://en.wikipedia.org/wiki/Taxicab_geometry) for melee, otherwise [Chebyshev distance](https://en.wikipedia.org/wiki/Chebyshev_distance).<br>NPC size is accounted for. |
| Hunt range | ✔️ Yes<sup>[2](https://cdn.discordapp.com/attachments/269673599554551808/870042879307956244/hmm.PNG)</sup> | Not 5 | Current NPC position | Uses Chebyshev distance.<br>NPC size is not accounted for. |
| Interaction range | ❌ No | 1 | Current NPC position,<br>but can be spawn point too<sup>[3](https://twitter.com/Skretzo/status/1450161474207367174)</sup> ? | Initiated through the e.g. `Talk-to` and `Trade` menu actions.<br>Confined to `max range + 1`.<br>Uses Chebyshev distance.<br>NPC size is accounted for. |
| Max range | ✔️ Yes<sup>[2](https://cdn.discordapp.com/attachments/269673599554551808/870042879307956244/hmm.PNG)</sup> | 7 | Spawn point | Uses Chebyshev distance.<br>NPC size is not accounted for. |
| Retreat interaction range | ❌ No<sup>[1](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | 7 + 11 | Spawn point | `max range + 11`.<br>Involves both 1) the area in which you can initiate the retreat/fleeing mode and 2) the area the NPC will keep interaction/focus on the player while in retreat mode unless canceled by being attacked from within the max range. |
| Wander range | ✔️ Yes<sup>[2](https://cdn.discordapp.com/attachments/269673599554551808/870042879307956244/hmm.PNG)</sup> | 5 | Spawn point | Confined to the area in which the NPC can increase its Chebyshev distance to the spawn point via pathfinding freely.<br>Uses Chebyshev distance.<br>NPC size is not accounted for. |

### Colours
![#FF0000](https://via.placeholder.com/15/FF0000/000000?text=+) `aggression range`  
![#7F0000](https://via.placeholder.com/15/7F0000/000000?text=+) `attack range`  
![#FF8000](https://via.placeholder.com/15/FF8000/000000?text=+) `hunt range`  
![#007F00](https://via.placeholder.com/15/007F00/000000?text=+) `interaction range`  
![#FF00FF](https://via.placeholder.com/15/FF00FF/000000?text=+) `max range`  
![#0000FF](https://via.placeholder.com/15/0000FF/000000?text=+) `retreat range`  
![#00FFFF](https://via.placeholder.com/15/00FFFF/000000?text=+) `spawn point`  
![#FFFF00](https://via.placeholder.com/15/FFFF00/000000?text=+) `wander range`

## Aggression range
Illustrations
| Default melee | Halberd melee | Example magic/ranged |
|:-------------:|:-------------:|:--------------------:|
| ![default melee aggression range](https://i.imgur.com/wLJbtvP.png) | ![halberd melee aggression range](?) | ![example magic/ranged aggression range](https://i.imgur.com/rB2G9GL.png) |

## Attack range
Illustrations
| Default melee | Halberd melee | Example magic/ranged |
|:-------------:|:-------------:|:--------------------:|
| ![default melee attack range](https://i.imgur.com/wywJ3ic.png) | ![halberd melee attack range]() | ![example magic/ranged attack range](https://i.imgur.com/aBnYNS5.png) |

# Overview of range types
| Name | Official | Default value | Origin | Info |
|------|:--------:|:-------------:|:------:|------|
| [Aggression range](#aggression-range) | ❌ No<sup>[[1]](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | 7 + 1 | Spawn point | `max range + attack range`. |
| [Attack range](#attack-range) | ✔️ Yes<sup>[[1]](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | 0<sup>[[1]](https://x.com/JagexAsh/status/1820729837528441306)</<sup> | Current NPC position<sup>[[1]](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | Uses [Manhattan distance](https://en.wikipedia.org/wiki/Taxicab_geometry) for melee, otherwise [Chebyshev distance](https://en.wikipedia.org/wiki/Chebyshev_distance).<br>NPC size is accounted for. |
| [Hunt range](#hunt-range) | ✔️ Yes<sup>[[2]](https://cdn.discordapp.com/attachments/269673599554551808/870042879307956244/hmm.PNG)</sup> | Not 5 | Current NPC position | Uses Chebyshev distance.<br>NPC size is not accounted for. |
| [Interaction range](#interaction-range) | ❌ No | 1 | Current NPC position | Initiated through e.g. the `Talk-to` menu action.<br>Confined to `max range + 1`.<br>Uses Chebyshev distance.<br>NPC size is accounted for. |
| [Max range](#max-range) | ✔️ Yes<sup>[[2]](https://cdn.discordapp.com/attachments/269673599554551808/870042879307956244/hmm.PNG)</sup> | 7 | Spawn point | Uses Chebyshev distance.<br>NPC size is not accounted for. |
| [Retreat interaction range](#retreat-interaction-range) | ❌ No<sup>[[1]](https://twitter.com/JagexAsh/status/1445060418163073034)</sup> | 7 + 11 | Spawn point | `max range + 11`.<br>Involves both 1) the area in which you can initiate the retreat/fleeing mode and 2) the area the NPC will keep interaction/focus on the player while in retreat mode unless canceled by being attacked from within the max range. |
| [Wander range](#wander-range) | ✔️ Yes<sup>[[2]](https://cdn.discordapp.com/attachments/269673599554551808/870042879307956244/hmm.PNG)</sup> | 5 | Spawn point | Confined to the area in which the NPC can increase its Chebyshev distance to the spawn point via pathfinding freely.<br>Uses Chebyshev distance.<br>NPC size is not accounted for. |

### Colours
![#FF0000](https://via.placeholder.com/15/FF0000/000000?text=+) `aggression range`  
![#7F0000](https://via.placeholder.com/15/7F0000/000000?text=+) `attack range`  
![#FF8000](https://via.placeholder.com/15/FF8000/000000?text=+) `hunt range`  
![#00C800](https://via.placeholder.com/15/00C800/000000?text=+) `interaction range`  
![#FF00FF](https://via.placeholder.com/15/FF00FF/000000?text=+) `max range`  
![#0000FF](https://via.placeholder.com/15/0000FF/000000?text=+) `retreat interaction range`  
![#00FFFF](https://via.placeholder.com/15/00FFFF/000000?text=+) `spawn point`  
![#FFFF00](https://via.placeholder.com/15/FFFF00/000000?text=+) `wander range`

![illustration](https://github.com/Skretzo/runelite-plugins/assets/53493631/e344b5d8-22c5-4299-8679-38cf5e751b4d)  
_Illustration of radius markers for a barbarian ranger in Barbarian Village._

## Aggression range
The aggression range (also known as _aggro_ range) is the combination of the [max range](#max-range) and the [attack range](#attack-range) of an NPC. It defines the outer limit of where the player can stand and still be attacked by the NPC. However, the NPC can (if forced by the player using e.g. a dragon spear special attack) attack the player from outside the aggression range as long as the player is standing inside. The shape of the aggression range depends on the attack type of the NPC and thus the [attack range](#attack-range). The origin of the aggression range is the same as that of the [max range](#max-range); the static spawn point of the NPC. The aggression range is accounting for the size of the NPC in the same way as the [attack range](#attack-range).

![aggression-range](https://user-images.githubusercontent.com/53493631/161166089-ef12d3f9-b781-4523-9dbc-5851987e3bce.gif)

## Attack range
The attack range of an NPC defines the extent of combat attacks performed by the NPC. The tile underneath the NPC itself is not part of the attack range. The shape of the attack range depends on the attack type the NPC is using. If the NPC is attacking with standard melee the attack range has a radius of 1 that excludes diagonals/corner tiles (`+`-shape). If the NPC is attacking with halberd melee or magic/ranged projectiles the attack range ends up as a square shaped area where diagonals/corner tiles are included (`□`-shape). The weapon the NPC is wielding is **not** necessarily a good indicator for the attack type of the NPC. [Prifddinas guards](https://oldschool.runescape.wiki/w/Guard_(Prifddinas)) have a halberd melee attack range of 1 instead of the standard attack range of 2 for players using a halberd. The [Fortress Guard](https://oldschool.runescape.wiki/w/Fortress_Guard#2) with a halberd by the Black Knights' Fortress oddly enough has a standard melee attack range and not a halberd melee attack range. The origin of the attack range is the current location of the NPC, which will dynamically change as the NPC is moving around. The attack range is accounting for the size of the NPC, meaning that the origin of the attack range consists of all the tiles the NPC is occupying and not just the south-west tile. See the [aggression range](#aggression-range) illustration for an example of a standard melee attack range.

## Hunt range
The hunt range is the area in which an aggressive NPC will search for nearby targets and initiate combat. The target is usually a player, but can also be another NPC like the [Khazard troopers](https://oldschool.runescape.wiki/w/Khazard_trooper) and [Gnome troops](https://oldschool.runescape.wiki/w/Gnome_troop) attacking each other at the Khazard Battlefield. The hunt range is also in use when e.g. the player is attempting to steal from a [thieving stall](https://oldschool.runescape.wiki/w/Thieving#Stalls) and ends up alerting a nearby NPC. The origin of the hunt range is the south-west tile of the NPC, which will dynamically change as the NPC is moving around. The size of the NPC is not accounted for in the hunt range, meaning that you will not be attacked by an NPC with a hunt range that is smaller than the NPC size when the player is standing next to the NPC on its northern or eastern side.

## Interaction range
The interaction range (also known as _talking_ range) is the area in which the NPC will remain focused on the player (_interaction mode_, constantly facing the player). _Interaction mode_ is triggered by initiating dialogue between the player and the NPC, usually through the `Talk-to` menu action. The interaction range is usually only 1, but NPCs in unreachable areas (such as [Bankers](https://oldschool.runescape.wiki/w/Banker) or NPCs in prison) will have a bigger interaction range. The origin of the interaction range is the south-west tile of the NPC, which will dynamically change as the NPC is moving around.

![interaction-range](https://user-images.githubusercontent.com/53493631/161168786-d58960c3-69dc-4163-8924-10edd164d12a.gif)

## Max range
The max range (also known as _retreat_, _fleeing_ or _cowardly_ range) is the area in which the NPC is confined to when it is in _retreat mode_. _Retreat mode_ is initiated by attacking an NPC from outside the [aggression range](#aggression-range). This behaviour can also be initiated for certain NPCs like [Chickens](https://oldschool.runescape.wiki/w/Chicken) and [Seagulls](https://oldschool.runescape.wiki/w/Seagull) by being in combat with them when they reach a critically low hitpoints value. The origin of the max range is the static spawn point of the NPC.

![max-range](https://user-images.githubusercontent.com/53493631/161169840-893c4b7c-456f-4e94-b166-0f000895d6bc.gif)

## Retreat interaction range
The retreat interaction range is the area in which the player can initiate _retreat mode_ with an NPC. Consequently, it is also the area in which the player must constrain its movement to for the NPC to still remain in _retreat mode_. The retreat interaction range equates to the [`max range`](#max-range)`+ 11 tiles`. The origin of the retreat interaction range is the static spawn point of the NPC.

![retreat-interaction-range](https://user-images.githubusercontent.com/53493631/161176818-957df801-0910-430c-85a8-0420650eda60.gif)

## Wander range
The wander range (also known as _roaming_ range) is the area in which the NPC can pathfind freely inside. The NPC is wandering inside this area by selecting one tile at a time inside the wander range and pathfinding to the selected tile. This process will also occur outside the wander range, and will only halt if the NPC is in combat (_attack mode_), in _interaction mode_ (see the [interaction range](#interaction-range) section) or in _retreat mode_ (see the [max range](#max-range) section). The wander range seems to always be smaller than the [max range](#max-range), but they are independent<sup>[[3]](https://twitter.com/JagexAsh/status/1444818004882120708)</sup>. The origin of the wander range is the static spawn point of the NPC.

![wander-range](https://user-images.githubusercontent.com/53493631/161166955-9701c54b-63ab-4981-b785-7201cea55eaf.gif)

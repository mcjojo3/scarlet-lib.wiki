# Scarlet Lib

Modern vanilla mechanics for Minecraft b1.7.3 on Babric + StationAPI, as an API for other mods.

Mod id `scarlet_lib`, package `mc.sayda.scarlet_lib`.

| Page | What it covers |
| :--- | :--- |
| [Getting Started](Getting-Started) | Adding the dependency |
| [Effects](Effects) | Status effects with amplifiers, the vanilla ones, your own |
| [Attributes](Attributes) | 1.21 attributes and modifiers |
| [Damage](Damage) | Damage types, fractional damage, the damage pipeline |
| [Entity Data](Entity-Data) | A saved NBT compound on every entity |
| [Body Size](Body-Size) | Player hitbox, eye height and model size |
| [Visibility](Visibility) | Who can see whom |
| [Commands](Commands) | `/effect`, `/attribute` and registering your own |
| [Configuration](Configuration) | Switching off the HUD and food changes; `AlwaysEdible` |

## Ground rules

- Most calls only act on the authoritative side: the server, or the integrated world in singleplayer. On a multiplayer client they do nothing.
- Hooks you register (providers, rules, modifiers) are called a lot. Keep them cheap.
- Prefer Scarlet Lib's hooks over your own mixins on the same code. They stack with other mods; two mixins on one method often don't.

# Configuration

Scarlet Lib changes a few things about how beta plays. Each can be switched off in
`config/scarlet_lib.properties`, which is written with the defaults the first time the game starts.
Restart after editing. On a server, use the same values on the server and for its players.

| Key | Default | What it does |
|---|---|---|
| `status_bars` | `true` | The HUD draws one heart per 2 points of max health (rows stack upward), armor on the right, and air above the armor whenever it is below full. Off: beta's own bars (always 10 hearts, air only underwater). |
| `food_needs_missing_health` | `true` | Food is only eaten while you are missing health. Off: beta eats it at full health too. |
| `cake_uses_max_health` | `true` | Cake can be eaten below your max health. Off: below 20, as in beta. |

A change that is switched off is never applied at all, so another mod is free to do the same job.

## For mod authors

- Turn a setting off only in your pack, not from code: the file belongs to the player.
- With `status_bars` off, health above 20 and air lost out of water are not shown. If your mod
  relies on either, say so in its description.
- A food item that should be edible at full health (as 1.21's golden apples) implements
  `mc.sayda.scarlet_lib.food.AlwaysEdible`:

```java
public class MyGoldenFruit extends TemplateFoodItem implements AlwaysEdible { ... }
```

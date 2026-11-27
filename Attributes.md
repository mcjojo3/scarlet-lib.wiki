# Attributes

1.21's attribute model for living entities, applied where beta uses the matching number.

## Reading

```java
double speed = Attributes.value(player, Attributes.MOVEMENT_SPEED);
double damage = Attributes.value(player, Attributes.ATTACK_DAMAGE, weaponDamage); // your own base
double ratio = Attributes.ratio(player, Attributes.SCALE);   // value / default, 1.0 = unmodified
int maxHealth = Attributes.maxHealth(player);                // rounded, beta health is whole numbers
```

The value is `(base + Σ add_value) × (1 + Σ add_multiplied_base) × Π (1 + add_multiplied_total)`, clamped to the attribute's range.

## Vanilla attributes

| Constant | Id | Default | Acts on |
| :--- | :--- | ---: | :--- |
| `MAX_HEALTH` | `generic.max_health` | 20 | max health; the HUD shows one heart per 2 points (rows stack upward), food and cake need missing health (see [Configuration](Configuration)) |
| `MOVEMENT_SPEED` | `generic.movement_speed` | 0.1 | walking and swimming acceleration |
| `ATTACK_DAMAGE` | `generic.attack_damage` | 1 | player melee |
| `ATTACK_KNOCKBACK` | `generic.attack_knockback` | 0 | player melee |
| `ARMOR` | `generic.armor` | 0 | players' armor points (worn armor is the base) |
| `KNOCKBACK_RESISTANCE` | `generic.knockback_resistance` | 0 | chance to ignore knockback (pre-1.16 style) |
| `SCALE` | `generic.scale` | 1 | the whole body, see [Body Size](Body-Size) |
| `STEP_HEIGHT` | `generic.step_height` | 0.5 | step-up height |
| `JUMP_STRENGTH` | `generic.jump_strength` | 0.42 | jump velocity |
| `GRAVITY` | `generic.gravity` | 0.08 | falling acceleration |
| `SAFE_FALL_DISTANCE` | `generic.safe_fall_distance` | 3 | fall damage |
| `FALL_DAMAGE_MULTIPLIER` | `generic.fall_damage_multiplier` | 1 | fall damage |
| `BLOCK_INTERACTION_RANGE` | `player.block_interaction_range` | 4 | block reach |
| `ENTITY_INTERACTION_RANGE` | `player.entity_interaction_range` | 3 | attack reach |
| `BLOCK_BREAK_SPEED` | `player.block_break_speed` | 1 | mining speed |

Defaults are beta's numbers where they differ from 1.21 (block reach 4, step height 0.5), so an entity without modifiers plays exactly like beta.

`Attributes.get(...)` takes an `Identifier`, or a string in any of these forms: `minecraft:generic.armor`, `generic.armor`, `armor` or 1.21.2's `minecraft:armor`. Ids in other namespaces are used as written.

## Stored modifiers

Saved with the entity in its [entity data](Entity-Data). Re-adding an id replaces the modifier.

```java
Identifier id = MyMod.NAMESPACE.id("ring_of_health");
Attributes.addModifier(player, Attributes.MAX_HEALTH,
        new AttributeModifier(id, 4, AttributeModifier.Operation.ADD_VALUE));

Attributes.getModifier(player, Attributes.MAX_HEALTH, id); // null when absent
Attributes.removeModifier(player, Attributes.MAX_HEALTH, id);
Attributes.getModifiers(player, Attributes.MAX_HEALTH);
```

Base values work the same way: `setBaseValue`, `baseValue`, `resetBaseValue`.

A respawned player is a new entity, so stored modifiers and base values don't survive death. Re-add them yourself if they should.

## Providers

For modifiers that follow your own state (equipment, effects, your player data), add a provider instead of storing modifiers. It runs on every read:

```java
private static final Identifier ROOTED = MyMod.NAMESPACE.id("rooted");

Attributes.addProvider((entity, attribute, sink) -> {
    if (attribute == Attributes.JUMP_STRENGTH && isRooted(entity)) {
        sink.accept(new AttributeModifier(ROOTED, -1, AttributeModifier.Operation.ADD_MULTIPLIED_TOTAL));
    }
});
```

Keep providers cheap. Compare attributes by identity, and create ids once, not per call.

## Client side

Beta works out movement, step height, jumping, mining speed and the body's size on the client. So:

- On a dedicated server, a player's stored modifiers and base values are sent to their own client when they change.
- Providers run on both sides. If yours reads your own data, that data has to be on the client too, or movement will disagree with the server.

## Your own attribute

```java
public static final Attribute MANA = Attributes.register(
        new Attribute(Identifier.of("mymod:max_mana"), 100, 0, 10000)); // id, default, min, max
```

Register it before any world loads (your `InitEvent` listener), so saved modifiers find it. Read it with `Attributes.value` like any other. `/attribute` works on it too.

# Damage

Beta's damage is a whole number from an entity, with no type. Scarlet Lib adds a type to every hit and lets damage be fractional.

## Dealing and healing

```java
Damage.deal(victim, attacker, 2.5, DamageTypes.MAGIC); // attacker may be null
Damage.deal(victim, null, 0.2, "mymod:bleeding");      // any namespaced id works
Damage.heal(entity, 0.5);
```

Amounts are in half-hearts. Fractions carry over per entity, so 0.2 every few ticks still adds up. Both act on the authoritative side only. `deal` returns false when nothing was dealt (yet).

To give a vanilla damage call a type, wrap it:

```java
Damage.withType("mymod:shock", () -> victim.damage(source, 4));
```

`Damage.currentType()` is the type of the hit being dealt right now (null outside one). `Damage.typeOf(source)` is what an untyped vanilla hit from that source counts as.

## The pipeline

Every hit on a living entity goes through these steps, in order:

1. The type is settled: yours, or one worked out from the vanilla cause.
2. Fire resistance blocks fire types (`DamageTypes.FIRE`).
3. Your modifiers run in registration order. Return the new amount, or 0 or less to cancel the hit.
4. Resistance takes 20% per level.
5. Effect damage pools soak what they can: other mods' pools first, absorption last (see [Effects](Effects)).
6. The hit lands. Then your listeners run with what got through.

```java
Damage.addModifier((victim, source, type, amount) ->
        type.equals(DamageTypes.FALL) && hasFeatherBoots(victim) ? amount * 0.5F : amount);

Damage.addListener((victim, source, type, dealt) -> {
    if (source instanceof PlayerEntity player && dealt > 0) onPlayerHurt(player, victim);
});
```

## Healing and melee

```java
Damage.addHealModifier((entity, amount) -> hasWounds(entity) ? amount * 0.6 : amount);

// A player's melee hit, server side, after it landed, with the final damage
Damage.addAttackListener((attacker, target, damage) -> lifeSteal(attacker, damage));
```

Heal modifiers apply to every heal that goes through vanilla's `heal` (regeneration, food, `Damage.heal`).

## Types

Vanilla hits get one of these automatically (constants in `DamageTypes`, all `minecraft:` ids):

`in_fire`, `on_fire`, `lava`, `fall`, `drown`, `in_wall`, `out_of_world`, `player_attack`, `mob_attack`, `arrow`, `thrown`, `fireball`, `explosion`, `player_explosion`, `cactus`, `lightning_bolt`, and `generic` for anything else.

`magic`, `wither` and `thorns` exist for mods and effects to use (poison and instant damage deal `magic`, wither deals `wither`).

Types are plain strings, so there's no registry. Pick a namespaced id for your own.

# Effects

Status effects with an amplifier, built on StationAPI's effect system. StationAPI saves them, syncs them and draws their icons.

## Using effects

```java
Effects.apply(entity, Identifier.of("minecraft:speed"), 200, 1); // Speed II for 10 seconds
Effects.apply(entity, Identifier.of("mymod:bleeding"), -1, 0);    // negative duration = infinite

Effects.has(entity, "speed");               // "speed" means minecraft:speed
Effects.amplifier(entity, "minecraft:speed"); // 0 = level I, -1 = not active
AmplifiedEffect effect = Effects.get(entity, id); // null when not active
Effects.remove(entity, id);
Effects.all(entity);
Effects.removeAll(entity);
```

`apply` replaces an active effect of the same type. It returns false if the effect is unknown, was vetoed, or the entity is dead. `apply`, `remove` and `removeAll` only act on the authoritative side.

## Vetoing effects

```java
Effects.addApplyFilter((entity, effect, duration, amplifier) ->
        !(isUndead(entity) && effect.equals(Identifier.of("minecraft:poison"))));
```

Return false to block it. Filters run before the effect is added.

## Your own effect

Register it while StationAPI's effect registry event runs:

```java
@EventListener
private static void registerEffects(EntityEffectTypeRegistryEvent event) {
    EffectTypes.register(MyMod.NAMESPACE.id("bleeding"), new EffectBehavior() {
        @Override
        public void onTick(AmplifiedEffect effect) {
            Entity entity = effect.getEntity();
            if (entity.world.isRemote || effect.getAge() % 20 != 0) return;
            if (entity instanceof LivingEntity living) {
                Damage.deal(living, null, 0.5 * (effect.getAmplifier() + 1), "mymod:bleeding");
            }
        }
    });
}
```

`EffectBehavior` hooks, all optional:

| Method | When |
| :--- | :--- |
| `onAdded(effect, appliedNow)` | Added. `appliedNow` is false when a client learns about an effect that was already active (the entity came into view). Loading a save doesn't call it. |
| `onTick(effect)` | Every tick while active |
| `onRemoved(effect)` | Expired or removed |
| `absorbs(effect, damageType)` | For pool effects: whether the pool soaks this damage type (default: every type) |
| `onPoolEmptied(effect)` | The pool just ran out (server side) |

Behaviours run on both sides. Check `effect.getEntity().world.isRemote` before server-only work.

`AmplifiedEffect` gives you `getAmplifier()`, `getAge()` (ticks since added), `getEntity()` and the pool (below).

Assets, as for any StationAPI effect:

- Icon: `assets/<namespace>/stationapi/textures/gui/effect/<path>.png`
- Lang: `gui.stationapi.effect.<namespace>.<path>.name` and `.desc` (the one-line description in the inventory)

## Damage pools (shields)

An effect can soak damage before health, as absorption does:

```java
@Override
public void onAdded(AmplifiedEffect effect, boolean appliedNow) {
    if (appliedNow) effect.setPool(8); // soaks 4 hearts
}

@Override
public boolean absorbs(AmplifiedEffect effect, String damageType) {
    return !damageType.equals(DamageTypes.MAGIC); // magic goes through
}

@Override
public void onPoolEmptied(AmplifiedEffect effect) {
    Effects.remove(effect.getEntity(), EffectTypes.id(effect.getType())); // the shield breaks
}
```

The pool is saved with the effect. Every other pool is used up before absorption's.

## Lookups

```java
EffectTypes.get("minecraft:speed"); // or get(Identifier); null when unknown
EffectTypes.id(type);
EffectTypes.behavior(type);
EffectTypes.isVanilla(id);
EffectTypes.all();
```

## Vanilla effects

`speed`, `slowness`, `haste`, `mining_fatigue`, `strength`, `weakness`, `jump_boost`, `regeneration`, `resistance`, `fire_resistance`, `water_breathing`, `night_vision`, `poison`, `absorption`, `levitation`, `darkness`, `conduit_power`, `instant_health`, `instant_damage`, `nausea`, `blindness`, `invisibility`, `slow_falling`, `wither`, `glowing`, `health_boost`, `dolphins_grace`.

They behave as in 1.21, with a few differences:

- Stat effects (speed, strength, health boost...) are [attribute](Attributes) modifiers, so they show up in attribute values.
- Invisibility hides completely. Beta has no partial invisibility (see [Visibility](Visibility)).
- Nausea warps the view the way a nether portal does (it builds up and fades), without the purple overlay.
- Glowing entities are drawn at full brightness and cannot be hidden: no `Visibility` rule, invisibility included, applies to them. Beta cannot draw 1.21's outline.
- Hunger, saturation, luck, unluck, bad omen and hero of the village are missing. Beta has no food meter, luck or raids.

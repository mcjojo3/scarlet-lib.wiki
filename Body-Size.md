# Body Size

A player's size: hitbox, eye height (and so the camera) and rendered model. It's the `generic.scale` attribute times whatever providers mods add.

## Changing a player's size

For uniform scaling, use the attribute:

```java
Attributes.addModifier(player, Attributes.SCALE,
        new AttributeModifier(MyMod.NAMESPACE.id("shrink"), -0.75, AttributeModifier.Operation.ADD_MULTIPLIED_TOTAL)); // quarter size
```

For anything else (a taller hitbox, a separate model size), add a provider. Each part is a multiplier on a vanilla player:

```java
BodySize.addProvider(player -> isGiant(player)
        ? new BodySize.Size(1.5F, 2F, 2F, 1.5F, 2F) // hitbox width, hitbox height, eye, model width, model height
        : BodySize.Size.DEFAULT);
```

`Size.uniform(s)` scales everything by `s`. Providers multiply together and run every tick on both sides, so their data has to be on the client too.

## Reading it

```java
BodySize.current(player);      // the Size as of the player's last tick
BodySize.heightScale(player);  // hitbox height / 1.8
BodySize.eyeHeight(player);    // eye height above the feet (1.62 normally)
BodySize.fit(player);          // resize right now, keeping the feet in place
```

Call `fit` if you change a player's size and need the new hitbox in the same tick.

## What follows the size

Scarlet Lib handles the knock-on effects, so you don't have to:

- Fluids, suffocation, pickup reach, bed reach, buckets, boats and piston facing all use the real body.
- Spawning and respawning push the player out of blocks using the real body, so a small player isn't lifted out of a low space.
- The server's movement checks accept the resized body.
- The walking animation, footsteps and view bobbing are paced by the model's height, so small legs don't move in slow motion.
- The shadow and name tag follow the size.
- Other players' sizes are sent to clients, so everyone sees the same body.

Movement speed, step height, jump strength and gravity are not scaled. Scale them yourself with [attributes](Attributes) if you want a small body to move like a small body.

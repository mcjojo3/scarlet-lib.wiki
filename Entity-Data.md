# Entity Data

Every entity carries an NBT compound that is saved with it, for your mod's own data.

```java
NbtCompound data = EntityData.of(entity);
data.putInt("mymod:charges", 3);

EntityData.has(entity, "mymod:owner");
EntityData.getString(entity, "mymod:owner");   // null when absent
EntityData.putString(entity, "mymod:owner", player.name);
EntityData.getDouble(entity, "mymod:heat");    // 0 when absent
EntityData.putDouble(entity, "mymod:heat", 0.5);
EntityData.getCompound(entity, "mymod:state"); // created if missing
```

- Prefix your keys with your namespace. Scarlet Lib's own keys start with `scarlet_lib:`.
- It's saved in the entity's NBT under `ScarletLibData`, and only written when it has something in it.
- It isn't synced to clients. Send what the client needs yourself.
- A respawned player is a new entity, and the data doesn't come along. Copy what you need when the player respawns.

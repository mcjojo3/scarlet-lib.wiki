# Commands

Beta has no command framework. Scarlet Lib takes typed commands from singleplayer chat (which it also turns on), server chat and the server console, and hands them to whatever is registered.

## Built in

Both are operator only.

```
/effect give <targets> <effect> [seconds] [amplifier]     seconds can be "infinite"
/effect clear [targets] [effect]

/attribute <target> <attribute> get [scale]
/attribute <target> <attribute> base get [scale]
/attribute <target> <attribute> base set <value>
/attribute <target> <attribute> base reset
/attribute <target> <attribute> modifier add <id> <value> <add_value|add_multiplied_base|add_multiplied_total>
/attribute <target> <attribute> modifier remove <id>
/attribute <target> <attribute> modifier value get <id> [scale]
```

Effects and attributes take short ids (`speed`, `scale`) or full ones (`minecraft:speed`, `mymod:max_mana`).

## Your own

```java
Commands.register("heal", Commands.Access.OPERATORS, (source, args) -> {
    String target = args.length > 0 ? args[0] : "@s";
    for (PlayerEntity player : Commands.targets(source, target)) {
        player.health = Attributes.maxHealth(player);
        source.reply("§aHealed " + player.name);
    }
}).usage("/heal [player]");
```

- `args` are the words after the command name.
- `Access.OPERATORS` limits the command to operators, the console and the singleplayer world owner. Leave it out for a command everyone may use. A command with both kinds of subcommands registers for everyone and calls `Commands.requireOp(source, name)` in the operator ones.
- `usage(...)` is what help shows. It defaults to `/name`.
- Register from your `InitEvent` listener, on both sides. Singleplayer runs commands on the client, and a dedicated server runs them on the server.
- Names are case-insensitive. Commands nobody registered are left to vanilla and other mods.

## With Retro Commands

When [Retro Commands](https://modrinth.com/mod/retrocommands) is installed, it runs every command and Scarlet Lib's own chat and console hooks stand down. Commands registered here are added to it, so you don't have to do anything:

- Retro Commands checks permissions. Non-operators get its "not found" reply for `Access.OPERATORS` commands.
- They show in its `/help`, and `/help <name>` prints their usage lines.
- Its config can disable them.
- If Retro Commands has a command with the same name, its own wins and yours isn't added. A warning goes to the log.

Retro Commands needs Java 21.

### Helpers

| Method | Does |
| :--- | :--- |
| `Commands.requireOp(source, name)` | False (and tells the sender) unless they're an operator |
| `Commands.targets(source, arg)` | Players for a name, `@s`, `@p` or `@a`. Tells the sender when nobody matches. |
| `Commands.number(source, arg)` | A `Double`, or null after telling the sender it isn't a number |
| `Commands.withNamespace(id)` | `"speed"` becomes `"minecraft:speed"` |
| `Commands.format(value)` | `2.0` prints as `2` |

There are no other selectors and no tab completion.

### CommandSource

| Method | Returns |
| :--- | :--- |
| `name()` | Who ran it |
| `isOp()` | Operators and the console. The singleplayer world owner counts as one. |
| `self()` | The player who ran it, null for the console |
| `findPlayer(name)` | An online player, case-insensitive, or null |
| `onlinePlayers()` | Everyone online |
| `reply(text)` | Sends a chat line. `§` colour codes work. |
| `isSingleplayer()` | True when the client and the game share one world |

`reply` wraps long text to beta's chat width and keeps the colour on every wrapped line. The console gets the text without colour codes. Beta clients drop chat lines over 119 characters, so on a server each wrapped line is cut there.

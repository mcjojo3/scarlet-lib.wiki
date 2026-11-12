# Visibility

Rules for who can see whom. A hidden entity isn't rendered (model, name tag and shadow), and mobs neither pick it as a target nor keep it as one.

```java
Visibility.addRule((viewer, target) -> isCloaked(target) && !isAlly(viewer, target));

boolean visible = Visibility.canSee(viewer, target);
```

- Return true to hide `target` from `viewer`.
- `viewer` is null when the question is "can mobs in general see it".
- Rules run on both sides. Rendering asks on the client, so the client needs the data your rule reads.
- The invisibility effect is a built-in rule. It hides completely, since beta has no partial invisibility.

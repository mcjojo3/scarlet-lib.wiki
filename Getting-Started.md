# Getting Started

Scarlet Lib isn't on a public Maven. Build it from source next to your mod, or publish it to your local Maven.

## From source

Clone the repository next to yours as `scarlet-lib`, then:

```kotlin
// settings.gradle.kts
include("scarlet-lib")
project(":scarlet-lib").projectDir = file("../scarlet-lib")
```

```kotlin
// build.gradle.kts
dependencies {
    implementation(project(path = ":scarlet-lib", configuration = "namedElements"))
    include(project(":scarlet-lib")) // optional: ship it inside your jar
}
```

Use `implementation(... "namedElements")`, not `modImplementation(project(...))`. Loom tries to read the library's jar at configuration time with the latter and fails.

Your build also needs the repositories Scarlet Lib's dependencies come from. Copy the `repositories` block from Scarlet Lib's `build.gradle.kts`, including the Modrinth `exclusiveContent` block.

## From mavenLocal

Run `gradlew publishToMavenLocal` in Scarlet Lib, then:

```kotlin
repositories { mavenLocal() }

dependencies {
    modImplementation("mc.sayda.scarlet_lib:scarlet-lib:0.1.0+b1.7.3")
}
```

## fabric.mod.json

```json
"depends": { "scarlet_lib": "*" }
```

## When to register things

Register hooks from your StationAPI `InitEvent` listener. Effects are the exception: they go in `EntityEffectTypeRegistryEvent` (see [Effects](Effects)).

Hooks are plain static lists with no priorities. They run in the order mods registered them.

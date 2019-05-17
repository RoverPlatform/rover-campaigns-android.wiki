---
title: Debug
permalink: /v2/android/modules/debug/
layout: module
version: v2
category: android
system_frameworks:
    - AppCompat
    - Kotlin Stdlib
    - Support Preference
    - Support v4
dependencies:
    - name: Core
      url: /android/modules/core/
---

# Debug

The Debug module adds certain useful bits of debug functionality to the Rover
SDK, namely a new `isTestDevice` boolean to each event that is tracked through
the EventQueue and a hidden activity for managing its value.

Note that it may safely be used in production as well as dev builds of your app,
but it is optional should you want to be extra sure that debug functionality
cannot be inadvertently exposed.

## Assembler

```kotlin
Rover.initialize(
    // ...,
    DebugAssembler()
)
```

The `DebugAssembler` doesn't take any parameters.

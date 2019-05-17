---
title: Experiences
permalink: /v2/android/modules/experiences/
layout: module
version: v2
category: android
system_frameworks:
    - AppCompat
    - Kotlin Stdlib
    - Support Design
    - Support RecyclerView
    - Support Transition
    - Support v4
    - Support Vector Drawable
dependencies:
    - name: Core
      url: /android/modules/core/
---

# Experiences

The Experiences module contains the `ExperiencesRepository` service which is
used to fetch and cache experiences from the server. In addition it includes the
UI components for rendering experiences and the universal/deep link support to
present them.

---

## Assembler

```kotlin
Rover.initialize(
    // ...,
    ExperiencesAssembler()
)
```

The `ExperiencesAssembler` doesn't take any parameters.

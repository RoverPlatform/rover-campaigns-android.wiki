# Getting Started

The Rover SDK has been split into two components: the new version of the Rover SDK itself which contains only the  Experiences rendering functionality, and the new Rover Campaigns SDK which contains the automation and campaigns functionality.  This gives you the benefit of being able to upgrade Rover components independently of one another going forward.

# Change Repositories

Ensure that you have Rover Campaigns maven repository is added to the dependencies → repositories block of your app-level build.gradle. The Rover SDK maven repository should already be present:

```groovy
// Before
dependencies {
    // ...
    repositories {
        // ...
        maven {
            url "http://roverplatform.github.io/rover-android/maven"
        }
    }
}
```

```groovy
// After
dependencies {
    // ...
    repositories {
        // ...
        // Repository containing the Rover Campaigns SDK:
        maven {
            url "http://roverplatform.github.io/rover-campaigns-android/maven"
        }
        // Repository containing the Rover SDK:
        maven {
            url "http://roverplatform.github.io/rover-android/maven"
        }

    }
}
```

Then, navigate to the module level build.gradle file that contains the `dependencies` block with the Rover dependencies. Replace all the Rover related dependencies with the new Rover SDK and Rover Campaigns dependencies.

```groovy
// Before
dependencies {
    // ...
    implementation "io.rover:core:2.2.12"
    implementation "io.rover:notifications:2.2.12"
    implementation "io.rover:experiences:2.2.12"
    implementation "io.rover:location:2.2.12"
    implementation "io.rover:debug:2.2.12"
}
```

```groovy
// After
dependencies {
    // ...
    implementation "io.rover.campaigns:core:3.6.1"
    implementation "io.rover.campaigns:notifications:3.6.1"
    implementation "io.rover.campaigns:debug:3.6.1"
    implementation "io.rover.campaigns:location:3.6.1"
    implementation "io.rover.campaigns:experiences:3.6.1"
}
```

Many Rover types have been moved and/or renamed to accommodate the split of the SDK. The main focus of this migration guide will be to aid you in resolving the newly unresolved references.

# Update XML References

Navigate to the `AndroidManifest.xml` file and change the `TransientLinkLaunchActivity` block to reflect the TransientLinkLaunchActivity package change.

```xml
// Before
<activity android:name="io.rover.experiences.ui.TransientLinkLaunchActivity">
    // ...
    // ...           
</activity>
```
```xml
// After
<activity android:name="io.rover.campaigns.core.routing.TransientLinkLaunchActivity">
    // ...
</activity>
```

Change the `ExperienceActivity` block in the `AndroidManifest.xml` to reference the new SDK's `RoverActivity`.

```xml
// Before
<activity
     android:name="io.rover.experiences.ui.containers.ExperienceActivity"
     android:theme="@style/AppTheme.NoActionBar" />
```

```xml
// After
<activity
    android:name="io.rover.sdk.ui.containers.RoverActivity"
    android:theme="@style/AppTheme.NoActionBar"
/>
```

If manually using `NotificationCenterListView` change the reference in the XML file where the `NotificationCenterListView` is referenced to instead reference the corresponding Campaigns `NotificationCenterListView`.

```xml
// Before
<io.rover.notifications.ui.NotificationCenterListView
  // ...
  />
```

```xml
// After
<io.rover.campaigns.notifications.ui.NotificationCenterListView
  // ...
  />
```

# Update Code References

## Rover renamed to RoverCampaigns

Navigate to where the Rover initialization code is based (typically a subclass of the Android Application class) and fix the unresolved references by changing references to `Rover` with references to `RoverCampaigns`.

```kotlin
// Before
// ...
import io.rover.core.CoreAssembler
import io.rover.core.Rover
import io.rover.debug.DebugAssembler
import io.rover.experiences.ExperiencesAssembler
import io.rover.location.LocationAssembler
import io.rover.notifications.NotificationsAssembler
// ...

Rover.installSaneGlobalHttpCache(this)

Rover.initialize(
    CoreAssembler(
        accountToken = "<YOUR_SDK_TOKEN>",
        application = this,
        urlSchemes = listOf("rv-rover-labs-inc"),
        associatedDomains = listOf("rover-labs-inc.rover.io"),
        endpoint = "$roverBaseUrl/graphql"
    ),
    NotificationsAssembler(
        // ...
    ),
    ExperiencesAssembler(),
    LocationAssembler(),
    DebugAssembler()
)
```

```kotlin
// After
// ...
import io.rover.campaigns.core.CoreAssembler
import io.rover.campaigns.core.RoverCampaigns
import io.rover.campaigns.debug.DebugAssembler
import io.rover.campaigns.experiences.ExperiencesAssembler
import io.rover.campaigns.location.LocationAssembler
import io.rover.campaigns.notifications.NotificationsAssembler
// ...

RoverCampaigns.installSaneGlobalHttpCache(this)

RoverCampaigns.initialize(
    CoreAssembler(
        accountToken = "<YOUR_SDK_TOKEN>",
        application = this,
        urlSchemes = listOf("rv-rover-labs-inc"),
        associatedDomains = listOf("rover-labs-inc.rover.io"),
        endpoint = "$roverBaseUrl/graphql"
    ),
    NotificationsAssembler(
        // ...
    ),
    ExperiencesAssembler(),
    LocationAssembler(),
    DebugAssembler()
)
```

If you have assemblers from other optional Rover modules added, they similarly will carry forward.

**Note:** There is a `Rover.initialize()` function exposed through the `Experiences` module, this is already called on initialization of the Experiences assembler so does not need to be called again here. Only `RoverCampaigns.initialize()` should be called.

Change all instances where `Rover.shared` or `Rover.sharedInstance` is called to `RoverCampaigns.shared` and change imports to reflect this.

```kotlin
// Before
Rover.shared?
Rover.sharedInstance
```

```kotlin
// After
RoverCampaigns.shared?
```

**Note:** The new `Rover.shared?` property is nullable.  You will need to use `!!` (or otherwise safe access) at all your usage sites.

## Activity Renamed

If `ExperienceActivity.makeIntent()` is called anywhere, replace this with `RoverActivity.makeIntent()`.

```kotlin
// Before
ExperienceActivity.makeIntent(this, experienceId = "<YOUR_EXPERIENCE_ID>", campaignId = null)
```

```kotlin
// After
RoverActivity.makeIntent(this, experienceId = "<YOUR_EXPERIENCE_ID>", campaignId = null)
```

**Note:** Experience IDs are now always required, even if you are launching an experience for a Rover Campaign.

## Cleaning Up the Remaining Imports
For any other imports that are unresolved, they must be replaced with the corresponding Campaigns SDK import, the easiest way to resolve this is to delete the unresolved imports and use the Android Studio auto import feature on any unresolved references in the code.

```kotlin
// Before
import io.rover.core.Rover
import io.rover.core.permissions.PermissionsNotifierInterface
import io.rover.notifications.ui.concerns.NotificationsRepositoryInterface
```

```kotlin
// After
import io.rover.campaigns.core.RoverCampaigns
import io.rover.campaigns.core.permissions.PermissionsNotifierInterface
import io.rover.campaigns.notifications.ui.concerns.NotificationsRepositoryInterface
```

## Remove usage of ID type

**Note:** There used to be an ID wrapper type, this has been removed. If you are instantiating Rover IDs, for
example for starting Experiences, they should be replaced by using the string directly.

```kotlin
// Before
ID(rawValue = "my-id")
```
```kotlin
// After
"my-id"
```

## Remove AttributeValue Wrappers

In 2.x, Attributes (used in user data and other places), involved wrapping all the primitive value types in an `AttributeValue` object.  This has been removed; `Attributes` is now `Map<String, Any>` and so you can set your primitive values (strings, ints, lists, and so on) directly without wrapping them in `AttributeValue`.

The migration is now complete.
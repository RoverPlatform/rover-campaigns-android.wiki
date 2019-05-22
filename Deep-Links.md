
Rover supports launching Experiences and other functionality such as  settings and notification center from deep links.

Deep links are for URIs that bear a custom schema specific to your app.

------

## Add Rover's Link Launch Activity to your Manifest

In order to present the Rover Settings or Notification Center functionality the rover provides a headless activity called `TransientLinkLaunchActivity`. This needs to be embedded in your `AndroidManifest.xml`.

```xml
<activity android:name="io.rover.campaigns.core.routing.TransientLinkLaunchActivity">
            <!-- The below intent filters will go here, read on -->
</activity>
```

It will need intent filters in order to capture the specific intents required to start the settings and notification center functionality. The deep link schema for settings is:

```
rv-myapp://presentSettings
```

The deep link schema for notification center is:

```
rv-myapp://presentNotificationCenter
```

The full manifest example is as follows:

```xml
<activity android:name="io.rover.campaigns.core.routing.TransientLinkLaunchActivity">
    <!-- for deep links to open the Campaigns SDK settings -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT"/>
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="rv-myapp" />
        <data android:host="presentSettings" />
    </intent-filter>

    <!-- for deep links to open the Campaigns SDK notification center-->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT"/>
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="rv-myapp" />
        <data android:host="presentNotificationCenter" />
    </intent-filter>
</activity>
```

In these examples `rv-myapp` is the *scheme*. Each Rover account has a unique URL scheme that is used to construct Rover deep link URLs that map to your application. You can find the URL scheme assigned to your Rover account in the [Rover Settings](https://app.rover.io/settings) app.

[[/assets/links/settings-app-url-scheme.jpg|Settings App]]

------

## Deep Link Handling

When creating a Rover Campaign with a notification that launches an experience when tapped, Rover Campaigns sends a deep link that conforms to a specific format, that must be handled in your app in order to launch Rover Experiences.

The schema of these deep links is:

```
rv-myapp://presentExperience?campaignID=xxx&experienceID=xxx
```

In this example `rv-myapp` is the *scheme* that matches the URL scheme assigned to your Rover account in the Rover Settings app. `presentExperience` is the *path*. `campaignID` and `experienceID` are parameters. In order to handle these links an activity needs to be declared in the manifest with intent filters to handle these deep links. An example of this is shown here:

```xml
<activity android:name="io.rover.example.ExampleMainActivity">
    <!-- for deep links to open experiences -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT"/>
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="rv-myapp" />
    </intent-filter>
</activity>
```

------

## Deep Link Routing

The deep link parameter can then be used to route to a Rover experience. Below shows an example of how this can be achieved:

```kotlin
val uri : Uri? = intent.data
// Tries to retrieve experienceID query parameter
val possibleExperienceId = uri?.getQueryParameter("experienceID")
// Tries to retrieve campaignID
val possibleCampaignId = uri?.getQueryParameter("campaignID")

if (uri?.scheme == "rv-myapp" && uri.host == "presentExperience" && possibleExperienceId != null) {
            startActivity(RoverActivity.makeIntent(packageContext = this, experienceId = possibleExperienceId, campaignId = possibleCampaignId))
}
```

------

## Rover SDK Integration

**Note:** The examples shown above are for supporting the Rover Campaigns SDK where the deep link schema is prescribed for your app and sent via Firebase Cloud Messaging. This is distinct from the Rover SDK where Experiences can be launched with a custom deep link schema. The examples above show an `Activity` handling a Rover Campaigns deep link then using routing to start a Rover SDK experience activity.

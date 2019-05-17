---
title: Deep and Universal Links
permalink: /v2/android/deep-universal-links/
layout: guide
version: v2
category: android
required_modules:
    - Core
    - Notifications
tertiary_navigation:
    - name: Add Rover's Link Launch Activity to your Manifest
      anchor: add-rovers-link-launch-activity-to-your-manifest
    - name: Deep Links
      anchor: deep-links
    - name: Universal Links
      anchor: universal-links
---

# Deep and Universal Links

Rover supports launching Experiences and other functionality from both deep and
universal links.

Deep links are for URIs that bear a custom schema specific to your app:

    rv-myapp://presentExperience=…

Universal links are for URIs that are valid web URLs that your app can also
handle in addition to being viewable in a vanilla web browser:

    https://myapp.rover.io/…

Note that Android's documentation does not make use of the term "Universal
Links".  Android instead supports both in the same manner.

<aside class="advanced">
Android has an additional feature, called <a
href="https://developer.android.com/training/app-links/verify-site-associations">App
Links</a>, in which if the host for a universal link includes a special bit of
server-side attestation, your app will be the automatic default to open a given
universal link.
<br><br>
Because Rover universal links are hosted automatically by Rover for you, this is
handled automatically.  No action is required on your part.
</aside>

<p class="read-more">
    {% include icons/book.svg %}
    Android's documentation explains more about how to handle Links within your app: <a href="https://developer.android.com/training/app-links/deep-linking">Create Deep Links to App Content</a>.
</p>

---

## Add Rover's Link Launch Activity to your Manifest

On Android, mapping any URIs to your application must always be done with Intent
Filters in your Manifest.  With Rover it is no different.

Rover provides a headless activity that accepts any Rover-powered deep or
universal link, `TransientLinkLaunchActivity`.

We’ll add an be setting up an Activity entry in your `AndroidManifest.xml` with
three intent filters: for deep links, one for http universal links, and one for
https universal links.  This activity does not display anything; it will
immediately open the appropriate content.

First add the Activity entry to the manifest:

```xml
<activity android:name="io.rover.experiences.ui.TransientLinkLaunchActivity">
    <!-- The below intent filters will go here, read on -->
</activity>
```

Now we'll follow through with adding the three intent filters below to that
Activity entry to enable the links themselves.


---

## Deep Links

Many of the resources in the Rover SDK can be navigated to via "deep link". A
Rover deep link is comprised of a scheme, a path and optional parameters. An
example of a Rover deep link that presents an experience might look like:

    rv-myapp://presentExperience?campaignID=xxx

In this example `rv-myapp` is the _scheme_, `presentExperience` is the _path_
and `campaignID=xxx` is a _parameter_.

A list of all the deep links supported by each module can be found in the
Modules section of the documentation.

Each Rover account has a unique URL scheme that is used to construct Rover deep
link URLs that map to _your_ application. You can find the URL scheme assigned
to your Rover account in the [Rover Settings](https://app.rover.io/settings)
app.

![Settings App]({{ "/assets/v2/ios/deep-links/settings-app.jpg" | absolute_url }})

Then add an intent filter for your deep links to the manifest entry we added
above for the Activity, with the deep link scheme you acquired above (here
assumed to be `rv-myapp`):

```xml
<activity>
    …
    <!-- for deep links -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT"/>
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="rv-myapp" />
    </intent-filter>
</activity>
```

Then ensure that the URL scheme is also provided to the CoreAssembler:

```kotlin
Rover.initialize(
    CoreAssembler(
        /* ... */
        urlSchemes = listOf("rv-myapp")
    )
    /* ... */
)
```

---

## Universal Links

Android apps can register themselves to handle URIs launched on the device that
match a given pattern.  This is analagous to an iOS feature called [Universal
Links](https://developer.apple.com/ios/universal-links/) that allows seamless
linking of content that can be accessed through both a browser and within your
app. Rover supports Universal Links for presenting Experiences.

An example of a universal Experience URL might look like:

    https://myapp.rover.io/my-great-experience

When a user opens this URL on a mobile device it will present the Experience
directly in your app. If the user doesn't have your app installed it will
fall-back to viewing the web-based version of the Experience in the browser.

Universal links are HTTP(s) links that are hosted by Rover, offering similar
functionality as deep links (but only displaying Rover Experiences), but unlike
deep links they can fall back to a web-powered version of your Experience when
viewed on a device without your app installed.

Similar to the URL scheme used by the Deep Links, each Rover account has a
unique domain that is used to construct Rover universal links. You can find the
domain assigned to your Rover account in the [Rover
Settings](https://app.rover.io/settings) app next to the URL scheme.

![Settings App]({{ "/assets/v2/ios/universal-links/settings-app.jpg" | absolute_url }})

Then add the intent filter for universal links to your Activity manifest entry,
given that your app universal link domain name is, for example,
`myapp.rover.io`:

```xml
<activity>
    …
    <!-- for http universal links/app links -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT"/>
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="http" android:host="myapp.rover.io" />
    </intent-filter>
</activity>
```

And then, for https:

```xml
<activity>
    …
    <!-- for https universal links/app links -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT"/>
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="https" android:host="myapp.rover.io" />
    </intent-filter>
</activity>
```

<aside class="important">
App Links auto-verification, which is what enables Android automatically opening your app for a universal link without prompting the user to choose between it or their web browser, can be a bit tricky to set up right.<br><br>

Make sure that <code>android:autoVerify="true"</code> XML attribute has been added to at least one of the http or https intent filters.  When it is enabled for one it is enabled for all.  However, if any of the app links intent filter hosts fails to verify, then App Links will fail for any such hosts defined in your manifest, including any that you have set up outside of Rover.<br><br>

Troubleshoot any issues by filtering your logcat output for <code>verifi</code> [sic] (and be sure not to be filtered to just your app's own process) while doing a fresh install of the app.  This should capture all of the relevant log messages from Android's verifier services.
</aside>

Then ensure that the domain is also provided to the CoreAssembler:

```kotlin
Rover.initialize(
    CoreAssembler(
        /* ... */
        associatedDomains = listOf("myapp.rover.io")
    )
    /* ... */
)
```

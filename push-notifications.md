---
title: Push Notifications
permalink: /v2/android/push-notifications/
layout: guide
version: v2
category: android
required_modules:
    - Core
    - Notifications
tertiary_navigation:
    - name: Firebase Instance ID Receiver
      anchor: firebase-instance-id-receiver
    - name: Firebase Message Receiver
      anchor: firebase-message-receiver
    - name: Firebase Token Clear Callback
      anchor: firebase-token-clear-callback
---

# Push Notifications

This guide walks you through setting up the Rover SDK in your app to enable push
notifications.

<aside class="info">
We have designed the SDK to afford implementers with a high degree of control
and a minimum of magic.  As such, there will be a little bit of boilerplate
required below, but this approach will make it easier for you to debug problems
and manage whatever unusual integration situations might arise in your app,
which is particularly handy when dealing with Google libraries such as FCM.
</aside>

---

## Receive Firebase Push Token

Because Rover is avoiding directly calling the FCM library itself, you'll need
to pass a closure into `NotificationsAssembler` for `requestPushToken` to allow
it to request the token from Firebase.  It was already included in the
`Rover.initialize(…)` example given in [Getting
Started](/android/#initialization), but it is repeated here for clarity:

```kotlin
NotificationsAssembler(
    // ...,
    requestPushToken = { tokenFutureCallback ->
        FirebaseInstanceId.getInstance().instanceId.addOnCompleteListener { task ->
            tokenFutureCallback(task.result?.token)
        }
    }
)
```

---

## Firebase Message Receiver

The FCM library calls your Firebase Message Receiver with the incoming push
notifications themselves.  They need to be delivered to the Rover SDK so they
can be populated into Android's notification drawer and added to the Rover
Notification Center.  The FCM library may also call it with a new push token in
the event of a remote update to the push token by Google.

Create a Firebase Message Receiver:

```kotlin
import com.google.firebase.messaging.FirebaseMessagingService
import com.google.firebase.messaging.RemoteMessage
import io.rover.core.Rover
import io.rover.notifications.pushReceiver

class FirebaseMessageReceiver : FirebaseMessagingService() {
    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        Rover.sharedInstance.resolve(PushReceiverInterface::class.java)?.onMessageReceivedData(
            remoteMessage.data
        )
    }

    override fun onNewToken(newToken: String?) {
        Rover.sharedInstance.resolve(PushReceiverInterface::class.java)?.onTokenRefresh(
            newToken
        )
    }
}
```

And add it to the application’s manifest:

```xml
<service android:name=".FirebaseMessageReceiver" android:exported="true">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
    <intent-filter>
         <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
     </intent-filter>
</service>
```

<aside class="advanced">
Note that in the event that you already have Firebase Cloud Messaging configured
in your application for receiving non-Rover pushes you can merge the logic above
(that, as you can see, is calling methods on Rover's
<code>PushReceiverInterface</code>) into your existing implementations of the
token and message receiver methods.
</aside>


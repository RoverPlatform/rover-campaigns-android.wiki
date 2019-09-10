Rover Campaigns includes support for integrating with the <a href="https://developer.ticketmaster.com/products-and-docs/sdks/presence-sdk/">
Ticketmaster Presence SDK</a>. This will allow your team to surface some Ticketmaster information within the Rover Audience and Campaigns tools.

The integration is indirect; you integrate both the Presence SDK and the Rover Campaigns SDK into your app, and write a little bit of glue code.

## Installing the Module
---
Import the Ticketmaster module:
```groovy
    implementation "io.rover.campaigns:debug:3.4.0"
```

Initialize the `TicketmasterAssembler`:
```kotlin 
    RoverCampaigns.initialize(
            ...,
            TicketmasterAssembler(),
            ...
        )
```        

Then you need to implement and configure a `PresenseLoginListener` in an Activity (as describe in the <a href="https://developer.ticketmaster.com/products-and-docs/sdks/presence-sdk/android/index.html">
Presence SDK documentation</a>), and then from there you'll resolve Rover Campaigns' `TicketmasterAuthorizer` objects
and call functions on it to keep Rover Campaigns up to date on Ticketmaster logins.

First, set the user's Ticketmaster credentials into Rover after a successful sign-in with the <a href="https://developer.ticketmaster.com/products-and-docs/sdks/presence-sdk/">
Presence SDK</a>. Implement the onMemberUpdated(backendName: TMLoginApi.BackendName, memberInfo: TMLoginApi.MemberInfo?) method and call the `setCredentials` method passing in values from the PresenceMember.

```kotlin
    override fun onMemberUpdated(backendName: TMLoginApi.BackendName, memberInfo: TMLoginApi.MemberInfo?) {
        RoverCampaigns.sharedInstance.ticketmasterAuthorizer.setCredentials(
            memberInfo?.memberId,
            memberInfo?.email,
            memberInfo?.firstName
        )
    }
```

Then clear the user's Ticketmaster credentials after a successful sign-out with the Presence SDK. Implement the `onLogoutSuccessful()` method and call the `clearCredentials` method.

```kotlin
override fun onLogoutSuccessful(backendName: TMLoginApi.BackendName) {
        RoverCampaigns.shared?.resolve(TicketmasterAuthorizer::class.java)?.clearCredentials()
}
```

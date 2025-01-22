#### Contents

- [Usage](#usage "Usage")
- [Initialization](#initialization "Initialization")
	- [1. Init](#1-init "Init")
	- [2. Set Contact](#2-set-contact "Set Contact")
	- [3. Clear Contact](#3-clear-contact "Clear Contact")
	- [4. Track Custom Event](#4-track-custom-event "Track Custom Event")
	- [5. Event Handler](#5-event-handler "Event Handler")

- [Push](#push "Push")
	- [1. Set Push Token](#1-set-push-token "Set Push Token")
	- [2. Clear Push Token](#2-clear-push-token "Clear Push Token")
	- [3. Get Push Token](#3-get-push-token "Get Push Token")
	- [4. Rich Push Notifications](#4-rich-push-notifications "Rich Push Notifications")
	- [5. Silent Push](#5-silent-push "Silent Push")

- [InApp](#inapp "InApp")
	- [1. Overlay InApp](#1-overlay-inapp "Overlay InApp")
		- [1.1. Pause](#11-pause "Pause")
		- [1.2. Resume](#12-resume "Resume")
	- [2. Inline InApp](#2-inline-inapp "Inline InApp")
		- [2.1. Load InApp](#21-load-inapp "Load InApp")
		- [2.2. Inline In-App Event Handler](#22-inline-inapp-event-hanlder "Inline In-App Event Handler")

## Usage
```csharp
using EmarsysBinding;
```

## Initialization

### 1. Init
Emarsys setup should be implemented in the native mobile to ensure `Setup` method is the first thing to be called. 

### iOS
The SDK initialisation should be done in `FinishedLaunching` in `AppDelegate.cs`.
```csharp
public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
{
  var config = Emarsys.Config.Build(
    "EMSXX-XXXXX", // your application code
    "XXXXXXXXXXXXX", // your predict merchant ID
    null, // shared keychain access group
    true // enable console logging
  );
  Emarsys.Setup(config);
  //...
  return base.FinishedLaunching(application, launchOptions);
}
```

#### Notification Center delegate

The recommended way of using the iOS SDK is to enable the SDK to automatically handle the arrived push messages and `TrackMessageOpen` calls for you, please configure the delegate in `FinishedLaunching`.

```csharp
public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
{
  //...  
  Emarsys.Setup(config);
  
  Emarsys.Push.SetDelegate();
  //...

  return base.FinishedLaunching(application, launchOptions);
}
```

### Android

#### Firebase

Follow Google's instructions to add the Google Play Services gradle plugin to your project: https://developers.google.com/android/guides/google-services-plugin

In order for push notifications to work, you need to obtain Firebase Cloud Messaging credentials for your app. Follow the instruction for the native SDK here: https://github.com/emartech/android-emarsys-sdk/wiki/Obtaining-Firebase-Cloud-Messaging-credentials, then copy the `google-services.json` file to the project directory of your MAUI project.

#### Messaging service

When the push token arrives from Firebase, we need to set it using `Emarsys.Push.SetPushToken()`. The recommended way of using the Android SDK is to enable the SDK to automatically handle `SetPushToken` and `TrackMessageOpen` calls for you, please register the service in your `/Android/AndroidManifest.xml` file.

```xml
<service android:name="com.emarsys.service.EmarsysFirebaseMessagingService" android:exported="false">
  <intent-filter>
    <action android:name="com.google.firebase.MESSAGING_EVENT"/>
  </intent-filter>
</service>
```

Additionally, you can set a custom notification icon, by specifying it as a meta-data in your application tag:

```xml
<meta-data
android:name="com.emarsys.mobileengage.small_notification_icon"
android:resource="@drawable/notification_icon"
>
```

For receiving push notifications in the background to work, the SDK has to be initialised in the `OnCreate` method of the `MainApplication.cs` file.

```csharp
public override void OnCreate()
{
  base.OnCreate();
  var config = Emarsys.Config.Build(
    this, //
    "EMSXX-XXXXX", // your application code
    "XXXXXXXXXXXXX", // your predict merchant ID
    null, // shared package names
    null, // shared secret
    true // enable console logging
  );
  Emarsys.Setup(config);
}
```

### 2. Set Contact

**The contact field ID should not be set to `3` (email). In order to prevent your customers' personal data (PII) from being stored in our cloud infrastructure, we require the use of unique, non-guessable and immutable contact identifiers. Customer IDs are considered secure. Salted email hash is no longer supported for new Mobile Engage implementations. To make sure the behavioural tracking is cross-devices (i.e. mobile and web), the Web Extend contact ID should also use Customer ID and match that used on mobile.**

After the application setup is finished, you can use the `setContact` method to identify the user with `contactFieldId` and `contactFieldValue`. Without `setContact` all events will be tracked as anonymous usage. 

```csharp
int contactFieldId = 100010824;
string contactFieldValue = "123ABC";
var error = await Emarsys.SetContact(contactFieldId, contactFieldValue);
```

### 3. Clear Contact

When the user signs out, we should use the `ClearContact` method. The method is going to automatically log in an anonymous user instead of the one leaving.

> `Note`
>
> No need to call `ClearContact` every time, even if the user isn't logged in. Just make sure it is called when the user logs out of the application.

```csharp
var error = await Emarsys.ClearContact();
```

### 4. Track Custom Event

If you want to track custom events, the `TrackCustomEvent` method should be used, where the `eventName` parameter is required, but the `eventAttributes` is optional.

```csharp
string eventName = "testingEventName";
Dictionary<string, string> eventAttributes = new Dictionary<string, string>
{
  { "key1", "value1" },
  { "key2", "value2" }
};
var error = await Emarsys.TrackCustomEvent(eventName, eventAttributes);
```

### 5. Event Handler

### iOS
In order to react to an event triggered by push notification or in-app message, you should set the Emarsys Emarsys handlers in the `FinishedLaunching` method of the `AppDelegate.cs`.

```csharp
public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
{
  // ...
  Emarsys.Push.SetEventHandler((eventName, payload) => 
  {
    string payloadString = payload?.Description ?? "No payload";
    Utils.DisplayAlert("Handle event", $"Event: {eventName}\nPayload: {payloadString}");
  });
  // ...
  return base.FinishedLaunching(application, launchOptions);
}
```

### Android
In order to react to an event triggered by push notification or in-app message, you should set the Emarsys Emarsys handlers in the `OnCreate` method of the `MainApplication.cs`.
```csharp
public override void OnCreate()
{
  // ...
  Emarsys.Push.SetEventHandler((context, eventName, payload) => 
  {
    string payloadString = payload?.ToString() ?? "No payload";
    Utils.DisplayAlert("Handle event", $"Event: {eventName}\nPayload: {payloadString}");
  });
  // ...
}
```

## Push

### 1. Set Push Token

### Android
The Emarsys SDK automatically handles setPushToken for the device and it is recommended to leave this to the SDK. However, if you have your custom implementation of `MessagingService`, please use the `SetPushToken()` method, to set the push token.

### iOS
The push token should be set natively when it arrives in `RegisteredForRemoteNotifications` in the `AppDelegate.cs`:
```csharp
public async void RegisteredForRemoteNotifications(UIApplication application, NSData deviceToken)
{
  var error = await Emarsys.Push.SetPushToken(deviceToken);
}
```

### 2. Clear Push Token

If you want to remove pushToken for the Contact, please use the `ClearPushToken()` method.

```csharp
var error = await Emarsys.Push.ClearPushToken();
```

### 3. Get Push Token

If you want to get the push token for the contact, please use the `GetPushToken()` method.

```javascript
var error = await Emarsys.Push.GetPushToken();
```

### 4. Rich Push Notifications

### iOS

Push notification could show media content and action buttons besides the title and body. Push notifications with these types of contents are called Rich Notifications.

1. Create a notification extension target
2. Reference to Emarsys Binding project
```xml
<ItemGroup>
  <ProjectReference Include="..\common\Public\Emarsys.Binding.csproj" />
</ItemGroup>
```
3. Import Emarsys Binding
```csharp
using EmarsysBinding;
```
4. Implement Emarsys `DidReceiveNotificationRequest`
```csharp
public override void DidReceiveNotificationRequest(UNNotificationRequest request, Action<UNNotificationContent> contentHandler)
{
  Emarsys.Push.DidReceiveNotificationRequest(request, contentHandler);
}
```
5. Implement Emarsys `TimeWillExpire`
```csharp
public override void TimeWillExpire()
{
  Emarsys.Push.TimeWillExpire();
}
```
**NOTE: The constructor should not contain any initialization logic.**

### 5. Silent Push

To be able to handle silent push, call set the event handle on the `FinishedLaunching` method in the `AppDelegate.cs`.

### iOS
```csharp
public override bool FinishedLaunching(UIApplication application, NSDictionary launchOptions)
{
  Emarsys.Push.SetSilentMessageEventHandler((eventName, payload) => 
  {
    Utils.DisplayAlert("Handle event", $"Event: {eventName}\nPayload: {payload?.Description ?? "No payload"}");
  });
}
```

### Android
To be able to handle silent push, call set the event handle on the `OnCreate` method in the `MainApplication.cs`.
```csharp
public override void OnCreate()
{
  Emarsys.Push.SetSilentMessageEventHandler((eventName, payload) => 
  {
    Utils.DisplayAlert("Handle event", $"Event: {eventName}\nPayload: {payload?.Description ?? "No payload"}");
  });
}
```

## InApp

### 1. Overlay In-App

#### 1.1. Pause

When a critical activity starts and should not be interrupted by In-App, use pause to pause method.

```csharp
Emarsys.InApp.Pause();
```

#### 1.2. Resume

In order to show In-App messages after being paused, use the resume method.

```csharp
Emarsys.InApp.Resume();
```

### 2. Inline InApp

In-App message that takes place in the application's view hierarchy. Multiple inline In-App components are allowed on one screen.

Create the element with component `ems:InlineInAppView`.

```xml
<ems:InlineInAppView
  x:Name="inlineInAppView"
  HorizontalOptions="Fill"
  HeightRequest="0" />
```

#### 2.1. Load In-App

In order to load the inline in-app, `LoadInApp` must be called with the corresponding viewId.

```csharp
inlineInAppView.LoadInApp("view-id");
```

#### 2.2. Inline In-App Event Handler
In order to react to an event triggered by inline in-app message, you should set the inline inapp event handler.
```csharp
inlineInAppView.SetEventHandler((eventName, payload) =>
{
  string payloadString = payload?.ToString() ?? "No payload";
  Utils.DisplayAlert("InlineInApp Event", $"Event: {eventName}\nData: {payloadString}");
});
```

#### 2.3. Inline In-App Completion Listener
In order to react to an event triggered by inline load completion, you should set the inline inapp completion listener.
```csharp
inlineInAppView.SetCompletionListener((error) =>
{
  if (error == null)
  {
    inlineInAppView.HeightRequest = 125;
  }
  else
  {
    Utils.LogResult("InlineInApp", error);
  }
});
```

#### 2.4. Inline In-App Close Listener
In order to react to an event triggered by inline closed, you should set the inline inapp close listener.
```csharp
inlineInAppView.SetCloseListener(() =>
{
  inlineInAppView.HeightRequest = 0;
});
```


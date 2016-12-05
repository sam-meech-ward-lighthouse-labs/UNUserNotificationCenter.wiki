# UNUserNotificationCenter

Before `UNUserNotificationCenter`, we used to have to handle all of our notification logic in the App Delegate.


## Setup a Notification

`UNUserNotificationCenter` uses the `UserNotifications`, so make sure to import that framework before you write any notification code. `import UserNotifications`

### Request Permission

* Before we can display any notifications to the user, we have to get authorization from the user to display notifications. We can do this by calling the following piece of code:

```swift
UNUserNotificationCenter.current() // 1
.requestAuthorization(options: [.alert, .sound, .badge]) // 2
{ (granted, error) in // 3
    
    guard granted else {
        print("Error authorizing \(error?.localizedDescription)")
        return
    }
    
    print("Success! Now we can send notifications")
}
```

1. `UNUserNotificationCenter.current()` returns the singleton user notification center, for your current app.
2. Then we just call requestAuthorization with an array of [`UNAuthorizationOptions`](https://developer.apple.com/reference/usernotifications/unauthorizationoptions).
3. When the user accepts or denies permission, the completion handler gets called.

It is best practice to only ask the user for permission when you need it. So if you're only going to display notifications to the user if they opt in for the messaging feature, only request permission when they try to opt in. However, if your uses notifications immediately, you can put this code in your `application(didFinishLaunchingWithOptions)` method.

### Display a Notification

Once we have permission, we can start to display notifications.

We can display a notification to the user, using any one of the follow triggers:

* *Push notifications* that are triggered from a server.
* *Timed notifications* that are triggered after a specified time interval.
* *Calendar notifications* that are scheduled to be triggered at a specified time and date.
* *Location notifications* that are scheduled to be triggered when a user enters or leaves a specific location.

#### Timed notifications

We use timed notifications when we want to display a local notification to the user after a specific amount of time has passed. This can be useful if you want to notify the user in exactly one hour.

```swift
let content = UNMutableNotificationContent() // 1
content.title = "Hi"
content.subtitle = "Hello"
content.body = "Just wanted to say Hi"
    
let trigger = UNTimeIntervalNotificationTrigger(timeInterval: 10.0, repeats: false) // 2
    
let request = UNNotificationRequest(identifier: "helloRequest", content: content, trigger: trigger) // 3
    
UNUserNotificationCenter.current().add(request) // 4
{ error in
    
    if let error = error {
        // Handle the error
        print("error adding notification: \(error.localizedDescription)")
        return
    }
    
    print("Successfully added notification to UNUserNotificationCenter")
}
```

1. Use the [`UNMutableNotificationContent`](https://developer.apple.com/reference/usernotifications/unmutablenotificationcontent) to define what will be seen in the notification.
2. For a simple, local notification; we're going to setup a [`UNTimeIntervalNotificationTrigger`](https://developer.apple.com/reference/usernotifications/untimeintervalnotificationtrigger) to execute in 10 seconds and never repeat.
3. Now we can create a [`UNNotificationRequest`](https://developer.apple.com/reference/usernotifications/unnotificationrequest) from the content and trigger. We also specify an identifier, this is so we can easily manage the notification if we need to cancel it or change when it's executed. 
4. Finally, we can add our request to the current `UNUserNotificationCenter` which will manage displaying the notification to the user. The `add` method also takes a completion handler, so we can check if the notification was added successfully.

By default, notifications only get displayed when your app is in the background. So if you were to run this right now, you would need to lock your phone, or go to the home screen in order to see the notification.

But what if we want to just display apple's default notifications while our app is running. Well, since iOS 10, we can use foreground notifications to get apple to do this for us.

#### Foreground notifications

To handle notifications within our application, we need to conform to the [`UNUserNotificationCenterDelegate`](https://developer.apple.com/reference/usernotifications/unusernotificationcenterdelegate). When a notification is recieved and our app is in the foreground, the `userNotificationCenter(_, willPresent:, withCompletionHandler:)` function gets called on the [`UNUserNotificationCenterDelegate`](https://developer.apple.com/reference/usernotifications/unusernotificationcenterdelegate). By using this method, we can act upon a notification while our app is in the foreground, and have apple present it as an alert within our app.

> The completion handler must be called by the end of the function.

Any object can conform to this protocol, which is great because we can create an object that's only responsibility is to handle the `UNUserNotificationCenterDelegate` methods. The quickest way to start testing notifications is to just put this code in the App Delegate:


```swift
class AppDelegate: UIResponder, UIApplicationDelegate, UNUserNotificationCenterDelegate { // 1
```

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    // Override point for customization after application launch.
    UNUserNotificationCenter.current().delegate = self // 2
	
	...
```

```swift
func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) { // 3
    completionHandler(.alert) // 4
}
```

1. Make sure the App Delegate conforms to the `UNUserNotificationCenterDelegate` protocol.
2. When the app finishes launching, set the app delegate as the current notificaiton center's delegate. 
3. Implement the `userNotificationCenter(_, willPresent:, withCompletionHandler:)` delegate method.
4. At the end of the function, we call the completion handler with the `.alert` parameter. The completion handler accepts [`UNNotificationPresentationOptions`](https://developer.apple.com/reference/usernotifications/unnotificationpresentationoptions), so we can pass in any presentation options here, like `.sound` if we want the notification to play the notification's sound. If we don't want to display an alert, we can just call the completion handler without any parameters `completionHandler([])`.


### Manage Notifications

Sometimes we want to check which notifications have already been added to the Notification Center. We can use the `getPendingNotificationRequests` method on the current Notification Center to get all scheduled notifications that haven't been executed yet. This method gives us an array of `UNNotificationRequest` objects and we can use their `identifier` to look for specific notifications:

```swift 
UNUserNotificationCenter.current().getPendingNotificationRequests { requests in // 1
    
   // 2
	let helloRequest = requests.filter({ request in
	    return request.identifier == "helloRequest"
	}).first
}
```

1. Get the pending notifications from the current Notification Center. Notice that we're using a closure here to handle the data. This is because `getPendingNotificationRequests` runs asynchronously on a different thread, so it will return immediately.
2. Filter the array of requests to only find the ones where the identifier is equal to "helloRequest". Since the identifier will be unique for each request, the array will return one item at most, so I can just get that single item by calling `.first`

#### Updating notifications

We update existing notifications in the exact same way that we create them. Once you have created a `UNNotificationRequest` with a specific `identifier`, any time you create a new `UNNotificationRequest` with that same `identifier` you will be updating the existing notification instead of creating a new one.


#### Remove notifications

If a notification is no longer applicable, like if a user needs to be reminded to open your app in the morning but they've already opened it, you will want to cancel the notification. We can cancel a notificaiton by removing it from the Notification Center using it's identifier:

```swift
UNUserNotificationCenter.current().removePendingNotificationRequests(withIdentifiers:["helloRequest"])
```

Calling `removePendingNotificationRequests` allows you to remove many notifications at once by passing in an array of their identifiers. 
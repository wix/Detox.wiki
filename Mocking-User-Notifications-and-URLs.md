
### Notifications

Detox supports mocking user notifications for iOS apps.

>NOTE: The mocking mechanism will not mimic the UI of a user notification. Instead, it will only simulate the flow of a user-selected notifications.

#### Notification Triggers

1. [Calendar Trigger](https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_calendar_trigger.json)
2. [Location Trigger](https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_location_trigger.json)
3. [Time Interval Trigger](https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_timeInterval_trigger.json)
4. [Push Trigger]
(https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_push_trigger.json)

#### Mocking App Launch with a Notification

Using `relauchApp()` with custom params will trigger the mocking mechanism.

```js
simulator.relaunchApp({userNotification: notification} ,done);
```
**Example:**

```js
describe('Background push notification', () => {
	beforeEach((done) => {
	  simulator.relaunchApp({userNotification: userNotificationPushTrigger}, done)
	});

	it('push notification from background', () => {
	  expect(element(by.label('From push'))).toBeVisible();
	});
});
```

#### Mocking Notification Reception on a Launched App

Use the `sendUserNotification()` method to send notification to running app.

```js
simulator.sendUserNotification(notification)
```

**Example:**
 
```js
 
describe('Foreground user notifications', () => {

beforeEach((done) => {
  simulator.relaunchApp(done);
});

it('Local notification from inside the app', (done) => {
  simulator.sendUserNotification(localNotification, () => {
    expect(element(by.label('from local notificaton'))).toBeVisible();
    done();
  });
 });
});
```

### Open from URL

#### Mocking App Launch from a URL

```js
simulator.relaunchApp({url: url}, done);
```

**Example:**

```js
describe('relaunchApp', () => {
    before((done) => {
      simulator.relaunchApp({url: `scheme://some.url`}, done);
    });
    it('should tap successfully', () => {
		expect(element(by.label('a label'))).toBeVisible();
    });
  });
```

#### Mocking Opening URL on a Launched App
```js
simulator.openURL(`scheme://some.url`);
```
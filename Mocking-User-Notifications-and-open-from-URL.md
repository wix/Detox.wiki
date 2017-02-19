Detox supports mocking both local and push notifications for iOS apps.

Using `relauchApp()` with custom params will trigger the mocking mechanism.

```js
simulator.relaunchApp(done)
```

### Notifications
>NOTE: The mocking mechanism will not mimic the UI of a push notification, instead, it will only simulate the code flow of a user tapping a notification.

#### Mocking Push Notification when app is shutdown
Define you push data according to the [following json](https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_push_trigger.json)

```js
simulator.relaunchApp({userNotification: userNotificationPushTrigger} ,done);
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


#### Mocking Local Notification when app is in foreground
There are 3 types of supported local notifications:

1. [Calendar Trigger](https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_calendar_trigger.json)
2. [Location Trigger](https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_location_trigger.json)
3. [Time Interval Trigger](https://github.com/wix/detox/blob/master/detox/ios/DetoxUserNotificationTests/user_notification_timeInterval_trigger.json)

All of which can be accessed using the same api:

```js
simulator.sendUserNotification(localNotification)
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

#### Launch app from URL when app is shutdown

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

#### Launch app from URL when app is in background/foreground
```js
simulator.openURL(`scheme://some.url`);
```
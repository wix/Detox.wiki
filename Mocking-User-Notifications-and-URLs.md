
### Notifications

Detox supports mocking user notifications for iOS apps.

>NOTE: The mocking mechanism will not mimic the UI of a user notification. Instead, it will only simulate the flow of a user-selected notifications.

#### Notification JSON Format

See the [user notifications JSON format documentation page](https://github.com/wix/detox/wiki/User-Notifications-JSON-Format-Documentation) for more information.

#### Mocking App Launch with a Notification

Using `relauchApp()` with custom params will trigger the mocking mechanism.

```js
await device.relaunchApp({userNotification: notification}, done);
```
**Example:**

```js
describe('Background push notification', () => {
	beforeEach(async () => {
	  await device.relaunchApp({userNotification: userNotificationPushTrigger}, done)
	});

	it('push notification from background', async () => {
	  await expect(element(by.label('From push'))).toBeVisible();
	});
});
```

#### Mocking Notification Reception on a Launched App

Use the `sendUserNotification()` method to send notification to running app.

```js
device.sendUserNotification(notification)
```

**Example:**
 
```js
 
describe('Foreground user notifications', () => {

beforeEach(async () => {
  device.relaunchApp();
});

it('Local notification from inside the app', (async) => {
  await device.sendUserNotification(localNotification);
  await expect(element(by.label('from local notificaton'))).toBeVisible();
 });
});
```

### Open from URL

#### Mocking App Launch from a URL

```js
await device.relaunchApp({url: url});
```

**Example:**

```js
describe('relaunchApp', () => {
    before(async () => {
      await device.relaunchApp({url: 'scheme://some.url'});
    });

    it('should tap successfully', async () => {
      await expect(element(by.label('a label'))).toBeVisible();
    });
  });
```

#### Mocking Opening URL on a Launched App
```js
await device.openURL('scheme://some.url');
```
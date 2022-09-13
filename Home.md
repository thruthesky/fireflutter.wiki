# FireFlutter

The simplest Firebase and Flutter framework for building social apps, shopping apps, CMS(content management system) apps, and more.


# User settings

- User settings are saved under user document. `/users/<uid>/user_settings/<docId> {...}`.
- User's common settings are saved in `/users/<uid>/user_settings/settings` document.
  - Use `MySettingsDoc` to build and display widgets based on the settings value.
  - Since `MySettingsDoc` is reactive, you don't need a state management or to call `setState()`.

```dart
MySettingsDoc(builder: (settings) {
  return SwitchListTile(
    title: Text('Notify new comments under my posts and comments'),
    value: settings[commentNotification] ?? false,
    onChanged: ((value) async {
      await updateMySettings({commentNotification: value});
    }),
  );
});
```

- Updating(Creating) a user setting document and deleting it.
  - This example code enables or disables messaging notifications with `CheckboxListTile` widget.

```dart
@override
Widget build(BuildContext context) {
  String id = '$type-create.${category.id}';
  return MySettingsDoc(
    id: id,
    builder: (settings) {
      return CheckboxListTile(
        value: settings == null ? false : true,
        onChanged: ((value) async {
          if (value == true) {
            await updateMySettings(id: id, {
              'action': '$type-create',
              'category': category.id,
            });
          } else {
            await deleteMySettings(id);
          }
        }),
        title: Text(category.title),
      );
    },
  );
}
```

- This is the sample screen of the code above.

![Push messaging settings screen](https://github.com/thruthesky/fireflutter/wiki/img/notification-settings-screen.jpg)

- This is the firestore doucment for the actions of the code above.

![Firestore messaging subscriptions](https://github.com/thruthesky/fireflutter/wiki/img/firestore-messaging-subscriptions.jpg)





- You can pass the setting's document id to `MySettingsDoc` to oberve different settings document under `/users/<uid>/user_settings` collection.

- Use `mySettings(uid)` in `FireFlutterMixin` to get the user's settings.






# Push Messaging


- User subscriptions for push messaging are saved in user's default setting document like below
  - `/users/<uid>/user_settings/{subscriptionId} {action: comment-create, category: qna}`
    - For query index, the field name must be unique. It cannot be like `comment-create.qna`. It must be like `action` or `category`.
    - But `subscriptionId` can be a unique document id like `comment-create.qna`, `post-create.discussion`.
    - if `{action: comment-create, category: qna}` is set, there will be a new message on a new comment in qna category.
    - if `{action: post-create, category: discussion}` is set, then there will be a messgae on new post on discussion category.

- User options for receiving all the comments under the user's posts or comments is saved like below
  - `/users/<uid>/user_settings/settings {notify-new-comment-under-my-posts-and-comments: true}`

- FireFlutter does not send message with topics. It only sends message with tokens.
  - If you need to send a message to all users(to all tokens), then use `Cloud Messaging` in Firebase Console.

- `/users/<uid>/fcm_tokens/<docId> {uid: ..., token: ...}`







- Push message works with `PostModel` and `CommentModel`.
  - When a new post is created, `PostModel.create()` will be invoked and push message is sent there.


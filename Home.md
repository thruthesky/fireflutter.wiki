# FireFlutter

The simplest Firebase and Flutter framework for building social apps, shopping apps, CMS(content management system) apps, and more.


# User settings

- User settings are saved under user document. `/users/<uid>/user_settings/<docId> {...}`






# Push Messaging



- User subscriptions for push messaging are saved like below
  - `/users/<uid>/user_subscriptions/{subscriptionId} {action: comment-create, category: qna}`
    - if `{action: comment-create, category: qna}` is set, there will be a new message on a new comment in qna category.
    - if `{action: post-create, category: discussion}` is set, then there will be a messgae on new post on discussion category.

- FireFlutter does not send message with topics. It only sends message with tokens.
  - If you need to send a message to all users(to all tokens), then use `Cloud Messaging` in Firebase Console.

- `/users/<uid>/fcm_tokens/<docId> {uid: ..., token: ...}`





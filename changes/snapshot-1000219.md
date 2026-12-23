## 1.3.0-261223 (1000219)
+ feat(NotificationListener): warn when KakaoTalk hides messages from its notifications
+ feat(events): add onMessageEdited
+ fix(events): notice every deletion, and don't deliver the message before it again
+ feat(chat): add room.image and event.unreadCount, and give sent photos as event.image
+ feat(chat): tell open chats apart with room.isOpenChat
+ feat(chat): take KakaoTalk's marks off event.message and tell who is mentioned
+ fix(chat): keep comments out of the room's session and give their thread as event.thread
+ fix(NotificationListener): read the sender of the newest message, not the oldest unread one

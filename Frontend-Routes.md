## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `header`
    + `main component`

The following routes, defined in `App`, will render components in the main component.

+ `/`
  + `Splash`
  
+ `/login`
  + `SessionForm`
  
+ `/register`
  + `SessionForm`
  
+ `/@me`
  + `ServerIndex`
    + `ServerIndexItem`
  + `FriendIndex`
    + `FriendItem`
  + `CurrentUserBox`
  
+ `/@me/friendId`
  + `ServerIndex`
    + `ServerIndexItem`
  + `FriendIndex`
    + `FriendItem`
  + `MessageIndex`
    + `MessageItem`
  + `CurrentUserBox`
    
+ `/channels/serverId/channelId`
  + `ServerSettingsBox`
  + `ServerIndex`
    + `ServerIndexItem`
  + `ChannelIndex`
    + `ChannelIndexItem`
  + `CurrentUserBox`
  + `MessageIndex`
    + `MessageItem`
  + `SubscriberIndex`
    + `SubscriberBox`
## users
```
// Anyone can read users
".read": "auth != null",
"$user": {
   // User can write and update only his own data
   ".write": "auth.uid === $user && (!newData.exists() || newData.hasChildren())",
   
   // Field validation
   "first_name": {
      ".validate": "newData.isString() && newData.val().length <= 200"
   },
   "last_name": {
      ".validate": "newData.isString() && newData.val().length <= 200"
   },
   "username": {
      ".validate": "newData.isString() && newData.val().length <= 200"
   },
   "email": {
      ".validate": "newData.isString() && newData.val().length <= 320"
    },
   // EnterToSend should be boolean
   "EnterToSend":{
      ".validate": "newData.val() == true || newData.val() == false"
    },
   // Invalid other fields
   "$other": {
      ".validate": false
    }
 }
```

## How unique chat_id is generating for one to one chat?
To make sure user1 and user2 should be part of only one chat, chat_id is generating by combination of both user's `uid`
```
function(user1,user2) {
    if( user1.uid > user2.uid ) {
      return 'chat-' + user1.uid + user2.uid;
    } else {
      return 'chat-' + user2.uid + user1.uid;
    }
}
```
So any chat's `$id` contains both the participant user's `uid`.


## user-chats
```
"$userId": {
  // I can only read only my chats
  ".read": "auth != null && auth.uid == $userId ",
     "$chatId": {
        // I can write to chat I'm part of
        ".write": "auth != null && $chatId.contains($userId)"
      },
     // Index on modified time to fetch chats order by latest to oldest
     ".indexOn": ["modifiedAt"]
 }
```

## chat-messages
```
"$chatId": {
    // I can read messages to chat I'm part of
    ".read": "auth != null && $chatId.contains(auth.uid)",
    // I can write messages to chat I'm part of
    ".write": "auth != null && $chatId.contains(auth.uid)",
    ".indexOn": ["createdAt"],
    "$messageId": {
       "text": {
         ".validate": "newData.isString() && newData.val().length <= 4000"
       },
       "uid": {
         ".validate": "newData.isString() && newData.val() == auth.uid"
       },
       "createdAt": {
         ".validate": "newData.isNumber()"
       },
       "file":{
         // File should have name, payload and size field and file size should be less than 10 MB
         ".validate": "newData.hasChildren(['name', 'payload', 'size']) && newData.child('name').isString() &&  newData.child('size').isNumber() && newData.child('size').val() < 10485760"
       }
    }
}
```
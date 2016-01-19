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
# users
**This table stores user's profile information and settings.**
* first_name
* last_name
* username  
  * this field not needed, will be removed in next release
* email
  * same as auth.email  
* EnterToSend
  * enter to send message setting

# user-chats
**This table stores user's chat lists.**
* modifiedAt
  * last modification time equal to `Firebase.ServerValue.TIMESTAMP`. modifiedAt will update on every message sent.
* lastMessage
  * last message of conversation to show in conversation list.
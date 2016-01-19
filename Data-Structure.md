# users
**This table stores user's profile information and settings.**
* first_name ( string )
* last_name ( string )
* username ( string )
  * this field not needed, will be removed in next release
* email ( string )
  * same as auth.email  
* EnterToSend ( boolean )
  * enter to send message setting

# user-chats
**This table stores user's chat lists.**
* modifiedAt  ( timestamp )
  * last modification time equal to `Firebase.ServerValue.TIMESTAMP`.
  * modifiedAt will update on every message sent.
* lastMessage
  * last message of conversation to show in chat list.
  * 
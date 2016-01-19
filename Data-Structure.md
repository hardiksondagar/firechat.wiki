# users
**This table stores user's profile information and settings.**
* first_name
  * _type_ **string**
* last_name
  * _type_ **string**
* username
  * _type_ **string**
  * this field not needed, will be removed in next release
* email
  * _type_ **string**
  * same as auth.email  
* EnterToSend
  * _type_ **boolean**
  * enter to send message setting

# user-chats
**This table stores user's chat lists.**
* modifiedAt
  * _type_ **timestamp**
  * last modification time equal to `Firebase.ServerValue.TIMESTAMP`.
  * modifiedAt will update on every message sent.
* lastMessage - Object
  * _type_ **Object**
  * last message of conversation to show in chat list.
  * 
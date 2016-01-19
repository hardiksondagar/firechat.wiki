## users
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

## user-chats
**This table stores user's chat lists.**
* modifiedAt
  * _type_ **timestamp**
  * last modification time equal to `Firebase.ServerValue.TIMESTAMP`.
  * modifiedAt will update on every message sent.
* lastMessage
  * _type_ **Object**
  * `{ text:"LAST_MESSAGE_TEXT", type:"LAST_MESSAGE_TYPE }`
  * last message of chat to show in chat list.

## chat-messages
**This table stores chat's messages.**
* createdAt
  * _type_ **timestamp**
  * equal to `Firebase.ServerValue.TIMESTAMP`.
* text
  * _type_ **string**
* uid
  * _type_ **str*ing*
  * `auth.uid` of sender
* file
  * _type_ **Object**
  * this node stores file
    * name - file name
    * payload - file data in base64
    * size - file size in bytes
    * type - file mimetype


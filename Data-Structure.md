# users

1. first_name
2. last_name
3. username - this field not needed, will be removed in next release 
4. email - same as auth.email 
5. EnterToSend - enter to send message setting

# user-chats

1. modifiedAt
   last modification time equal to `Firebase.ServerValue.TIMESTAMP`. modifiedAt will update on every message sent.
2. lastMessage
   last message of conversation to show in conversation list.

**associationMessage**
----
  Emitted when user sends message in association chat
* **Event**

  `association`

* **Event Receive Content**

   ```json
    {
      "associationChatMessageID": 34,
      "userName": "Peter",
      "message": "Dies ist eine Nachricht",
      "roleColor": "#FFFF",
      "roleName": "Admin",
      "createdAt": "2020-12-24 05:30:21" 
    }
   ```
  or if system message:
   ```json
    {
      "associationChatMessageID": 34,
      "systemMessage": "<b>Peter</b> hat den Verband verlassen",
      "type": "userJoin",
      "colorClass": "danger",
      "createdAt": "2020-12-24 05:30:21" 
    }
   ```
  roleColor and roleName return empty string if no management role

* **Server Example**

  ```php
  //Create association
  $association = Association::fromID(2);

  //Create ReSiSocket
  $socket = ReSiSocket::getInstance();

  //Get SocketID of Association
  $associationSocketCode = $  $association->getAssociationCode();
  
  //Returns new ChatMessage
  $associationChatMessage = UserDepartment::createNew($associationID, $userID, $message);

  //Emit Vehicle Details of new UserVehicle to user with $userSocketID
  $socket->emitAssociationMessage($associationChatMessage->getAssociation()->getAssociationCode(), $associationChatMessage->toArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("associationMessage", (associationMessageObject) =>{   
    console.log(`
       User sent message (only if no system message)
       ${associationMessageObject.associationMessage}
    `);
    //Add message to chat
   });
   ```
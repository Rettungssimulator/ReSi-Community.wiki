**associationMessage**
----
  Wird ausgeführt, wenn eine Nachricht im Verband gesendet wird
* **Event**

  `association`

* **Event Receive Content**

   ```json
    {
      "associationChatMessageID": 34,
      "systemMessage": "<b>Peter</b> hat den Verband verlassen",
      "colorClass": "danger",
      "createdAt": "2020-12-24 05:30:21" 
    }
   ```
  or if system message:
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
  roleColor and roleName return empty string if no management role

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
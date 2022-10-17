**newCall**
----
  Emitted when new Call is generated
* **Event**

  `newCall`

* **Event Receive Content**

   ```json
    {
      "userMissionID": 509,
      "alertingTime": "03:18 Uhr am 12.06.",
      "callDialog": {
        "id": "8",
        "dialog": "Kommen sie schnell, es ist alles überflutet",
        "injured": "Es gibt noch keine verletzte Person.",
        "name": "Mein Name ist Jung",
        "object": "Ich bin im Keller und zack - alles unter Wasser",
        "place": "Ich bin an der Rotterdammer Straße in Düsseldorf"
      }
    }
   ```

* **Server Example**

  ```php
  //Create user
  $user = User::fromUserID(14);

  //Create ReSiSocket
  $socket = ReSiSocket::getInstance();

  //Get SocketID of User
  $userSocketCode = $user->getSocketID();

  //Create class for socket
  $userCall = UserMission::generateNew($user->getUserID());

  $socket->emitNewCall($userSocketCode,$userCall->toNewCallArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("newCall", (callObject) =>{   
    console.log(`
       New Call received at ${callObject.alertingTime}
       of Type ${callObject.callDialog.id}
       (ID: ${callObject.userMissionID})
    `);
   });
   ```
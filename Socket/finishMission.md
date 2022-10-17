**finishMission**
----
  Emitted when Mission finished
* **Event**

  `finishMission`

* **Event Receive Content**

   `integer`

* **Server Example**

  ```php
  //Create user
  $user = User::fromUserID(14);

  //Create ReSiSocket
  $socket = ReSiSocket::getInstance();

  //Get SocketID of User
  $userSocketCode = $user->getSocketID();

  $socket->emitFinishMission($userSocketCode,505);
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("finishMission", (userMissionID) =>{   
    console.log(`
       Mission with ID ${userMissionID} just finished
    `);
   });
   ```
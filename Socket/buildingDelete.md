**buildingDelete**
----
  Emitted when user deletes building
* **Event**

  `buildingDelete`

* **Event Receive Content**

   ```json
    {
      "userBuildingID": 34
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

  //Emit building delete
  $socket->emitBuildingDelete($userSocketCode, 34);
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("buildingDelete", (buildingObject) =>{   
    console.log(`
       User deleted building with id ${buildingObject.userBuildingID}
    `);
    //Delete Building
   });
   ```
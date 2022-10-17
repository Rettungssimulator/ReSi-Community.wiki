**vehicleMove**
----
  Emitted when user moves vehicle to different department
* **Event**

  `vehicleMove`

* **Event Receive Content**

   ```json
    {
      "userVehicleID": 34,
      "userDepartmentID": 17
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

  //Emit Vehicle Details of new UserVehicle to user with $userSocketID
  $socket->emitVehicleRename($userSocketCode, array("userVehicleID" => 34, "userDepartmentID" => 17));
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("vehicleMove", (vehicleObject) =>{   
    console.log(`
       User moved vehicle ${vehicleObject.userVehicleID}
       to ${vehicleObject.userDepartmentID}
    `);
   });
   ```
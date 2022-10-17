**vehicleRename**
----
  Emitted when user changes department Name
* **Event**

  `vehicleRename`

* **Event Receive Content**

   ```json
    {
      "userVehicleID": 34,
      "userVehicleName": "HH 17/46"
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
  $socket->emitVehicleRename($userSocketCode, array("userVehicleID" => 34, "userVehicleName" => "HH 17/46"));
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("vehicleRename", (vehicleObject) =>{   
    console.log(`
       User changed name of ${vehicleObject.userVehicleID}
       to ${vehicleObject.userVehicleName}
    `);
    //Change Department Name in Department List
   });
   ```
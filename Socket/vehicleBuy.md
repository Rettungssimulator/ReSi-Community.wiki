**vehicleBuy**
----
  Emitted whens user Buys new Vehicle
* **Event**

  `vehicleBuy`

* **Event Receive Content**

   ```json
    {
      "userVehicleID": 15,
      "userVehicleName": "FF BB 48/2",
      "userDepartmentID": 187,
      "vehicleShortName": "MTF"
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
  
  //Returns new UserVehicle
  $newUserVehicle = UserVehicle::createNew($userID, $userVehicleName, $vehicleID, $userBuildingID);

  //Emit Vehicle Details of new UserVehicle to user with $userSocketID
  $socket->emitVehicleBuy($userSocketCode, $newUserVehicle->toBuyArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("vehicleBuy", (vehicleBuyObject) =>{   
    console.log(`
       User bought
       ${vehicleBuyObject.userVehicleName}
       of type ${vehicleBuyObject.vehicleShortName}
       and placed it on Department with ID ${vehicleBuyObject.userDepartmentID}
       (UserVehicleID: ${vehicleBuyObject.userVehicleID})
    `);
    //Add Vehicle to Department List
   });
   ```
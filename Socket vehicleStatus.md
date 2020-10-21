**vehicleStatus**
----
  Emitted whens server registers a vehicle changing status
* **Event**

  `vehicleStatus`

* **Event Receive Content**

   ```json
    {
      "userVehicleID": 15,
      "userVehicleName": "Florian Hanover HLF 20",
      "userVehicleStatus": 3,
      "userMissionID": 60,
      "userDepartmentID": 7,
      "countPersonal": 9,
      "vehicleShortName": "HLF 20",
      "vehicleID": 1
    }
   ```

* **Server Example**
  
  ```php
  //Create user
  $user = User::fromUserID(14);

  //Create Socket
  $socket = new Socket();

  //Get SocketID of User
  $userSocketCode = $user->getSocketID();

  //Create class for socket
  $vehicleStatus = VehicleStatus::fromVehicle($vehicle);

  //Emit Vehicle Status update as Array to user with $userSocketID
  $socket->emitVehicleStatus($userSocketCode,$vehicleStatus->toArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("vehicleStatus", (vehicleStatusObject) =>{   
    createRadioMessage(vehicleStatusObject);
    console.log(`
       ${vehicleStatusObject.userVehicleName}
       changed Status to ${vehicleStatusObject.userVehicleStatus}
       (ID: ${vehicleStatusObject.userVehicleID})
    `);
    //Change Status in department List
   });
   ```
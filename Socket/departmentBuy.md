**departmentBuy**
----
  Emitted when user Buys new Department
* **Event**

  `departmentBuy`

* **Event Receive Content**

   ```json
    {
      "userDepartmentID": 34,
      "userDepartmentName": "Feuerwache HH 15",
      "userDepartmentType": 1,
      "location": {
        "lat": 54.2512562,
        "lng": 16.481521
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
  
  //Returns new UserVehicle
  $newUserDepartment = UserBuildingFactory::createNew($userID, $departmentID, $userDepartmentName, $lat, $lng);

  //Emit Vehicle Details of new UserVehicle to user with $userSocketID
  $socket->emitDepartmentBuy($userSocketCode, $newUserDepartment->toBuyArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("departmentBuy", (departmentBuyObject) =>{   
    console.log(`
       User bought
       ${departmentBuyObject.userDepartmentName}
       of type ${departmentBuyObject.userDepartmentType}
       and placed it at ${departmentBuyObject.location.lat} | ${departmentBuyObject.location.lng}
       (ID: ${departmentBuyObject.userDepartmentID})
    `);
    //Add Department to Department List
   });
   ```
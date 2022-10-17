**buildingAssigned**
----
  Emitted when user assignes building to control center
* **Event**

  `buildingAssigned`

* **Event Receive Content**

   ```json
    {
      "userBuildingID": 34,
      "assingedToUserBuildingID": 77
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
   
  $buildingID = 34;
  $controlCenterID = 77;
  //Get UserBuilding
  $building = UserBuildingFactory::fromID($buildingID);
  $building->setAssignedControlCenter($controlCenterID);

  //Emit Building Assign
  $emit = new BuildingAssigned($buildingID, $controlCenterID);
  $socket->emitBuildingAssigned($userSocketCode, $emit->toArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("buildingAssigned", (buildingAssignedObject) =>{   
    console.log(`
       User assigned
       ${buildingAssignedObject.userBuildingID}
       to Control Center ${buildingAssignedObject.assingedToUserBuildingID}
    `);
   });
   ```
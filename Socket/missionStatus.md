**missionStatus**
----
  Emitted whens server registers a mission changing status
* **Event**

  `missionStatus`

* **Event Receive Content**

   ```json
    {
      "userMissionID": 505,
      "userMissionProgress": 0.57,
      "userMissionStatus": 2,
      "icon": "flood",
      "missingVehicles": {
        "lf": 1, 
        "dlk_tmf": 1, 
        "elw1":  1
      },
      "patientCount": 2,
      "openFMS5": true,
      "newCustomMissionName": "NULL|string",
      "timestamp": "YYYY-MM-DD HH:mm:SS",
      "isShared": false,
      "userName": "string"
    }
   ```
   
   ```json
    {
        "userMissionID": 505,
        "userMissionProgress": 0.57,
        "userMissionStatus": 3,
        "icon": "flood",
        "userMissionFinishTime": "ISO 8601 Timestamp",
        "missingVehicles": {},
        "patientCount": 1,
        "openFMS5": true,
        "newCustomMissionName": "NULL|string",
        "timestamp": "YYYY-MM-DD HH:mm:SS",
        "isShared": false,
        "userName": "string"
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
  $missionStatus = new MissionStatus($userMissionID, $userMissionProgressInPercent, $userMissionIcon, $missingVehicles, $userMissionStatus);

  //Emit Vehicle Status update as Array to user with $userSocketID
  $socket->emitMissionStatus($userSocketCode, $missionStatus->toArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("missionStatus", (missionStatusObject) =>{   
    console.log(`
       Mission with ID ${missionStatusObject.userMissionID}
       changed Status to ${missionStatusObject.userMissionStatus}
       (Progress: ${missionStatusObject.userMissionProgress * 100})
       Icon: ${missionStatusObject.icon}
       The Finish time only exists in Status 3: ${missionStatusObject.userMissionFinishTime}
    `);
   });
   ```
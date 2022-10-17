**newMission**
----
  Emitted when new Call is accepted and new mission is created
* **Event**

  `newMission`

* **Event Receive Content**

   ```json
    {
      "userMissionID": 509,
      "userMissionName": "Überflutete Straße/Eigen Name",
      "icon": "flood",
      "address": "Rotterdamer Straße Düsseldorf",
      "location": {
        "lat": 54.2512562,
        "lng": 16.481521
      },
      "patientCount": 0,
      "isShared": false,
      "userName": "TutePlays"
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
  $userMission = UserMission::fromID(1);

  $socket->emitNewMission($userSocketCode,$userMission->toNewMissionArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("newMission", (missionObject) =>{   
    console.log(`
       New Mission accepted at address ${missionObject.address}
       Name: ${missionObject.userMissionName}
       Icon URL: "images/marker/missions/${missionObject.icon}_0.png"
       Position: Lat: ${missionObject.location.lat} | Lng: ${missionObject.location.lng}
       (ID: ${missionObject.userMissionID})
    `);
    let mapMarker = eval("mission_" + missionObject.icon + "_1");
   });
   ```
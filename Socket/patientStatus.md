**patientStatus**
----
  Emitted when server registers a patient changing status  or new patient
* **Event**

  `patientStatus`

* **Event Receive Content**

    ```js
    const userPatientStatus = 
      {
          1: "At Mission",
          2: "Getting treated at mission",
          3: "In Vehicle",
          4: "In Building",
          5: "Released"
      }
    ```

   ```json
    {
      "userPatientID": "int",
      "userPatientProgress": "float",
      "userPatientStatus": "int",
      "userVehicleID": "int",
      "userBuildingID": "int",
      "userPatientNeedsNA": "bool",
      "userPatientFinishTime": "unix timestamp [if not null]",
      "userPatientName": "string [if new patient]",
      "userMissionID": "int [if new patient]"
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


  //Create Patient
  $patient = UserPatient::fromID(5);    
  
  //Create class for socket
  $patientStatus = PatientStatus::fromUserPatient($patient);

  //Emit Vehicle Status update as Array to user with $userSocketID
  $socket->emitPatientStatus($userSocketCode, $patientStatus->toArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("patientStatus", (missionStatusObject) =>{   
    console.log(`
       Patient with ID ${missionStatusObject.userPatientID}
       changed Status to ${missionStatusObject.userPatientStatus}
       (Progress: ${missionStatusObject.userPatientProgress * 100})
       Connected to Vehicle: ${missionStatusObject.userVehicleID}
       The Finish time only exists in Status 3: ${missionStatusObject.userPatientFinishTime}
    `);
   });
   ```
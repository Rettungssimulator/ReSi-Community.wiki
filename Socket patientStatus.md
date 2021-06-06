**patientStatus**
----
Löst aus, wenn ein Patient den Status ändert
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
      "userPatientID": 505,
      "userPatientProgress": 0.57,
      "userPatientStatus": 3,
      "userVehicleID": 2,
      "userBuildingID": 149
    }
   ```
   
   ```json
    {
          "userPatientID": 505,
          "userPatientProgress": 0.57,
          "userPatientStatus": 2,
          "userVehicleID": 2,
          "userPatientFinishTime": 15215125221,
          "userBuildingID": null
    }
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
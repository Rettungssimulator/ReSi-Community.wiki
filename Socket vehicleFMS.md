**vehicleFMS**
----
  Emitted whens server registers a vehicle changing status
* **Event**

  `vehicleFMS`

* **Event Receive Content**

   ```json
    {
      "userVehicleID": 15,
      "userVehicleName": "Florian Hanover HLF 20",
      "userVehicleFMS": 3,
      "userMissionID": 60,
      "userDepartmentID": 7,
      "countPersonal": 9,
      "vehicleShortName": "HLF 20",
      "vehicleID": 1
    }
   ```

*  **Client Example**

   ```javascript
   socket.on("vehicleFMS", (vehicleFMSObject) =>{   
    createRadioMessage(vehicleFMSObject);
    console.log(`
       ${vehicleFMSObject.userVehicleName}
       changed Status to ${vehicleFMSObject.userVehicleFMS}
       (ID: ${vehicleFMSObject.userVehicleID})
    `);
    //Change Status in department List
   });
   ```
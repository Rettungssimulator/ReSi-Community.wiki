**vehicleDelete**
----
Löst aus, wenn der Nutzer ein neues Fahrzeug löscht/verkauft
* **Event**

  `vehicleDelete`

* **Event Receive Content**

   ```json
    {
      "userVehicleID": 15
    }
   ```

*  **Client Example**

   ```javascript
   socket.on("vehicleDelete", (vehicleObject) =>{   
    console.log(`
       The Vehicle with userVehicleID ${vehicleObject.userVehicleID} was sold or deleted
    `);
    //Add Vehicle to Department List
   });
   ```
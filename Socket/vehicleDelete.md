**vehicleDelete**
----
  Emitted whens user Sells or deletes vehicle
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
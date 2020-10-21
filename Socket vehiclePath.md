**vehiclePath**
----
  Emitted whens vehicle starts new route
* **Event**

  `vehiclePath`

* **Event Receive Content**

   ```json
    {
      "userVehicleID": 15,
      "vehicleID": 41,
      "userVehicleStatus": 3,
      "userVehicleName": "FF HH 07-HLF20-01",
      "path": [
        [51.222222, 6.815271, 4000], 
        [51.462412, 6.95241, 2000], 
        [...]
      ]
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

  //Generate Path
  $path = UserVehiclePath::fromUserVehicleID($userVehicleID);

  //Emit Vehicle Path as Array to user with $userSocketID
  $socket->emitVehiclePath($userSocketCode,VehiclePath::fromUserVehiclePath($path)->toArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("vehiclePath", (vehiclePathObject) =>{   
    //remove old possible vehicleMarker
    //Create Vehicle Marker on map
    let startLocation = vehiclePathObject.path[0];
    if(vehiclePathObject.userVehicleStatus == 3)
    {
      L.marker([startLocation[0], startLocation[1]], {icon: eval("vehicle_" + vehiclePathObject.vehicleID + "_animation")}).addTo(mymap);
    }else
    {
      L.marker([startLocation[0], startLocation[1]], {icon: eval("vehicle_" + vehiclePathObject.vehicleID)}).addTo(mymap);
    }   
    //Draw Route on Map
    //Animate Vehicle Marker along route on map
    console.log(`
       Vehicle ${vehiclePathObject.userVehicleID} (${vehiclePathObject.userVehicleName})
       of type ${vehiclePathObject.vehicleID}
       is in Status ${vehiclePathObject.userVehicleStatus}
       and has ${vehiclePathObject.path.length} Path Points
    `);
    //Change Status in department List
   });
   ```
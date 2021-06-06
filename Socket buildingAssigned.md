**buildingAssigned**
----
  Löst aus, wenn ein Gebäude einer Leitstelle untergeordnet wird
* **Event**

  `buildingAssigned`

* **Event Receive Content**

   ```json
    {
      "userBuildingID": 34,
      "assingedToUserBuildingID": 77
    }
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
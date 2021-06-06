**buildingDelete**
----
Löst aus, wenn ein Gebäude gelöscht wird
* **Event**

  `buildingDelete`

* **Event Receive Content**

   ```json
    {
      "userBuildingID": 34
    }
   ```

*  **Client Example**

   ```javascript
   socket.on("buildingDelete", (buildingObject) =>{   
    console.log(`
       User deleted building with id ${buildingObject.userBuildingID}
    `);
    //Delete Building
   });
   ```
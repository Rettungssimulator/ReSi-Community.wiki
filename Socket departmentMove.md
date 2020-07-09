**departmentMove**
----
  Emitted when user moves Department
* **Event**

  `departmentMove`

* **Event Receive Content**

   ```json
    {
      "userDepartmentID": 34,
      "userDepartmentName": "Feuerwache HH 15",
      "userDepartmentType": 1,
      "location": {
        "lat": 54.2512562,
        "lng": 16.481521
      }
    }
   ```

*  **Client Example**

   ```javascript
   socket.on("departmentMove", (departmentMoveObject) =>{   
    console.log(`
       User move
       ${departmentMoveObject.userDepartmentName}
       of type ${departmentMoveObject.userDepartmentType}
       to ${departmentMoveObject.location.lat} | ${departmentMoveObject.location.lng}
       (ID: ${departmentMoveObject.userDepartmentID})
    `);
   });
   ```
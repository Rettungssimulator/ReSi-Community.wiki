**departmentBuy**
----
  Wird beim Erwerb eines neue Gebäudes ausgelöst
* **Event**

  `departmentBuy`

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
   socket.on("departmentBuy", (departmentBuyObject) =>{   
    console.log(`
       User bought
       ${departmentBuyObject.userDepartmentName}
       of type ${departmentBuyObject.userDepartmentType}
       and placed it at ${departmentBuyObject.location.lat} | ${departmentBuyObject.location.lng}
       (ID: ${departmentBuyObject.userDepartmentID})
    `);
    //Add Department to Department List
   });
   ```
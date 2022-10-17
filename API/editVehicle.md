**/api/editVehicle/**
----
  Edits UserVehicle
* **URL**

  /api/editVehicle/

* **Authentication:**

    `Authenticated`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `userVehicleID=[integer]` 
  
  **Optional:**
  
  `userVehicleName=["string"]`
  
  `userBuildingID=["integer"]`
  
  `maxVehiclePersonal=["integer"]`
  

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`


* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/editVehicle",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleID": 46,
              "userVehicleName": "Neuer Fahrzeug Name",
              "maxVehiclePersonal": 4
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
    
     ```javascript
        $.ajax({
            url: "/api/editVehicle",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleID": 46,
              "userVehicleName": "Neuer Fahrzeug Name",
              "userDepartmentID": 21
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
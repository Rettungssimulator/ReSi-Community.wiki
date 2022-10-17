**/api/editVehicleGraphicSet/**
----
  Various API Endpoints for editing or creating vehicleGraphicSet
* **URL**

  /api/editVehicleGraphicSet/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`

    `Active`

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required [create]:**
    
  `name=[string limit 50]`
   
  `description=[string limit 250]`
   
  `isPublic=[boolean]`   
  
   **Required [assignVehicleGraphic]:**
    
  `userVehicleGraphicID=[integer]`
   
  `userVehicleGraphicSetID=[integer]`
   
  `vehicleID=[integer]`    
  
  **Required [removeVehicleGraphic]:**
    
  `userVehicleGraphicID=[NULL]`
   
  `userVehicleGraphicSetID=[integer]`
   
  `vehicleID=[integer]`   

  **Required [deleteVehicleGraphicSet]:**
     
  `userVehicleGraphicSetID=[integer]`

  **Optional:**


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success", "userVehicleGraphicID": X}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/editVehicleGraphicSet",
            dataType: "json",
            type : "POST",
            data: {
              "name": "Name des Sets",
              "description": "Beschreibung des Sets",
              "isPublic": true
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```    
    Assign vehicleGraphic
    ```javascript
        $.ajax({
            url: "/api/editVehicleGraphicSet",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleGraphicID": 2,
              "userVehicleGraphicSetID": 1,
              "vehicleID": 8
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```    
    Remove vehicleGraphic
    ```javascript
        $.ajax({
            url: "/api/editVehicleGraphicSet",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleGraphicID": "null",
              "userVehicleGraphicSetID": 1,
              "vehicleID": 8
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```    
    Delete vehicleGraphicSet
    ```javascript
        $.ajax({
            url: "/api/editVehicleGraphicSet",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleGraphicSetID": 1
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
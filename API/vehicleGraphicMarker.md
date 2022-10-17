**/api/vehicleGraphicMarker/**
----
  API Endpoint for getting vehicleGraphicMarker data as json
* **URL**

  /api/vehicleGraphicMarker/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required [create]:**
   
  `userVehicleID=[integer]` 
  
  **Optional:**


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success", "userVehicleGraphicID": X}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"}, userVehicleGraphicID: "int", iconHeight: "int", iconWidth: int, anchorX: int, anchorY: int}`
    
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/vehicleGraphicMarker",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleID": 1
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
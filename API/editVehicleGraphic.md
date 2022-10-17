**/api/editVehicleGraphic/**
----
  Various API Endpoints for editing or creating vehicleGraphic
* **URL**

  /api/editVehicleGraphic/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`

    `Active`

    `50 missions solved`
    

* **Method:**
  
  `POST` 
  
* **URL Params**

   None

* **Data Params**

  `action=[string]`

  **Required [action = create]:**
   
  `userVehicleGraphicName=[string limit 50]` 
  
  `userVehicleGraphicDescription=[string limit 250]`
   
  `vehicleID=[integer]`   
  
  `fromSide=[boolean]`   

  `isFictive=[boolean]`   

  `isPublic=[boolean]`   

  `canUse=[boolean]`  

  `graphicOff=[base64 string]`

  `graphicAni=[base 64 string]`

  `anchorX=[integer]`

  `anchorY=[integer]`

  `withCarrier=[null|boolean]`

  **Required [action = edit]:**

  `userVehicleGraphicID=[integer]`

  `userVehicleGraphicName=[string limit 50]` 
  
  `userVehicleGraphicDescription=[string limit 250]`
   
  `vehicleID=[integer]`   
  
  `fromSide=[boolean]`   

  `isFictive=[boolean]`   

  `isPublic=[boolean]`   

  `canUse=[boolean]`  

  `graphicOff=[base64 string]`

  `graphicAni=[base 64 string]`

  `anchorX=[integer]`

  `anchorY=[integer]`

  `withCarrier=[null|boolean]`

  **Required [action = delete]:**

  `userVehicleGraphicID=[integer]`

  **Optional:**


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success", data : {"userVehicleGraphicID": X}}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
* **Sample Call:**
  
    Create 
    ```javascript
        $.ajax({
            url: "/api/editVehicleGraphic",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleGraphicName": "Name der Grafik",
              "userVehicleGraphicDescription": "Beschreibung der Grafik",
              "vehicleID": 1,
              "fromSide": true,
              "isFictive": false,
              "isPublic": true,
              "canUse": true,
              "graphicOff": "file",
              "graphicAni": "file",
              "anchorX": 50,
              "anchorY": 50,
              "withCarrier": true
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
    Delete 
    ```javascript
        $.ajax({
            url: "/api/editVehicleGraphic",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleGraphicID": 1
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
**/api/backalarm/**
----
  Backalarm Vehicle
* **URL**

  /api/backalarm/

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
  
  OR
  
  `userMissionID=[integer]` 
  
  **Optional:**
  
  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`


* **Sample Call:**

    ```javascript
    $.ajax({
        url: "/api/backalarm",
        dataType: "json",
        type : "POST",
        data: {
          "userVehicleID": 57
        },
        success : function(r) {
          console.log(r);
        }
    });
    ```
    
    ```javascript
    $.ajax({
        url: "/api/backalarm",
        dataType: "json",
        type : "POST",
        data: {
          "userMissionID": 505
        },
        success : function(r) {
          console.log(r);
        }
    });
    ```
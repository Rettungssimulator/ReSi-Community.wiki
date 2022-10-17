**/api/sellVehicle/**
----
  Sells Vehicle of User
* **URL**

  /api/sellVehicle/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `userVehicleID=[integer]` 

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/sellVehicle",
            dataType: "json",
            type : "POST",
            data: {
              "userVehicleID": 3,
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
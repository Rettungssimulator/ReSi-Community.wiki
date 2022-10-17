**/api/buyVehicle/**
----
  Buys Vehicle and places it in the department of the user
* **URL**

  /api/buyVehicle/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `vehicleID=[integer]` 
  
  `userDepartmentID=[integer]` 
     
  `currency=["marken" / "muenzen"]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success", userVehicleID: "123" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
  * **Code:** 402 PAYMENT REQUIRED <br />
      **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/buyVehicle",
            dataType: "json",
            type : "POST",
            data: {
              "vehicleID": 3,
              "userDepartmentID": 57,
              "currency": "muenzen"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
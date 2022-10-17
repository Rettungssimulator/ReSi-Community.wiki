**/api/buyDepartment/**
----
  Buys Department and places it on the Map
* **URL**

  /api/buyDepartment/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `departmentType=[integer]` 
  
  `userDepartmentName=[string]` 
  
  `lat=[float]` 
  
  `lng=[float]` 
     
  `currency=["marken" / "muenzen"]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success", userDepartmentID : ${newuserBuildingID} }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
  * **Code:** 402 PAYMENT REQUIRED <br />
      **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/buyDepartment",
            dataType: "json",
            type : "POST",
            data: {
              "departmentType": 1,
              "userDepartmentName": "Neue Feuerwache",
              "lat": 51.42069,
              "lng": 6.9420,
              "currency": "marken"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
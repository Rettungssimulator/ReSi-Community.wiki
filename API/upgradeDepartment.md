**/api/upgradeDepartment/**
----
  upgradesDepartmentSpace by 1
* **URL**

  /api/upgradeDepartment/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `userBuildingID=[integer]` 
     
  `currency=["marken" / "muenzen"]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
  * **Code:** 402 PAYMENT REQUIRED <br />
      **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/upgradeDepartment",
            dataType: "json",
            type : "POST",
            data: {
              "userDepartmentID": 43,
              "currency": "muenzen"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
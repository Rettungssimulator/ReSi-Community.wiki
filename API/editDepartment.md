**/api/editDepartment/**
----
  Edits Department
* **URL**

  /api/editDepartment/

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
  
  `edit=["edit" / "location" / "collapse" / "share" / "delete"]` 
  
  **Optional:**
  
  `lat=[float]` 
  
  `lng=[float]` 
     
  `userDepartmentName=["string"]`

  `assignedControlCenter=["int"]`

  `vaule=["bool"]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`


* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/editDepartment",
            dataType: "json",
            type : "POST",
            data: {
              "userDepartmentID": 217,
              "edit": "edit",
              "userDepartmentName": "Leitstelle Böblingen",
              "assignedControlCenter": 219,
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
    
     ```javascript
        $.ajax({
            url: "/api/editDepartment",
            dataType: "json",
            type : "POST",
            data: {
              "userDepartmentID": 15,
              "edit": "location",
              "lat": 51.42512,
              "lng": 7.35161,
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```     
    ```javascript
        $.ajax({
            url: "/api/editDepartment",
            dataType: "json",
            type : "POST",
            data: {
              "userDepartmentID": 15,
              "edit": "collapse",
              "value": "true"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
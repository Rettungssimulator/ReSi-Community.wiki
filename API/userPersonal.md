**/api/userPersonal/**
----
  Plans a course for an user or unplans it; Assigns userPersonal to userVehicle
* **URL**

  /api/userPersonal/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `action="planCourse"`
   
  `userPersonalID=[integer]` 
  
  `courseIDs=[integer array]` 
  
  **-**
  
  `action="assignVehicle"`
  
  `userPersonalID=[integer]`
  
  `userVehicleID=[integer|NULL]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success"}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/userPersonal",
            dataType: "json",
            type : "POST",
            data: {
              "action": "planCourse",
              "userPersonalID": 1,
              "courseIDs": [3,56,389]
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```    
    ```javascript
        $.ajax({
            url: "/api/userPersonal",
            dataType: "json",
            type : "POST",
            data: {
              "action": "assignVehicle",
              "userPersonalID": 1,
              "userVehicleID": 3
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
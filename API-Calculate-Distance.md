**/api/calculateDistance/**
----
  Calculates distance between userVehicle in S1 and userMission

* **URL**

  /api/calculateDistance/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   `userVehicleID=[integer]`
   
   `userMissionID=[integer]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Distance in km as float`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/calculateDistance",
            type : "GET",
            dataType: "json",
            data: {
                "userVehicleID": 42,
                "userMissionID": 1337
            },
            success : function(r) {
                console.log(r);
            }
        });
    ```
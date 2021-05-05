**/api/userVehicles/**
----
  Gets Vehicles of user
    
* **URL**

  /api/userVehicles/

* **Authentication:**

    `Authenticated`
    
    `Not Blocked`

* **Method:**
  
  `GET` 
  
*  **URL Params**

   **Optional:**
 
   `id=[integer]`
   

* **Data Params**

  None

* **Success Response:**

    * **Code:** 200 <br />
        **Content:** 
        ```javascript 
        { 
            "userVehicleID" : 43,
            "userBuildingID" : 15,
            "userVehicleName" : "Name",
            "userMissionID" : null,
            "vehicleID": 2,
            "fms" : 5,
            "fakeFms" : 4,
            "minPersonal": 1,
            "maxPersonal": 9
        }
        ```
    
    * **Code:** 200 <br />
        **Content:** 
        ```javascript 
        [ 
            { 
                "userVehicleID" : 43,
                "userBuildingID" : 15,
                "userVehicleName" : "Name",
                "userMissionID" : 566,
                "vehicleID": 2,
                "fms" : 5,
                "fakeFms" : 4,
                "minPersonal": 1,
                "maxPersonal": 9
            },
            {
                "userVehicleID" : 55,
                "userBuildingID" : 11,
                "userVehicleName" : "Name",
                "userMissionID" : null,
                "vehicleID": 6,
                "fms" : 2,
                "fakeFms" : 2,
                "minPersonal": 2,
                "maxPersonal": 3
            }
        ]
        ```

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/userVehicles",
            dataType: "json",
            type : "GET",
            success : function(r) {
              console.log(r);
            }
        });
    ```
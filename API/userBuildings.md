**/api/userDepartments/**
----
  Gets Departments of user
    
* **URL**

  /api/userDepartments/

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
            "userBuilingID" : 43,
            "buildingType": 1,
            "userBuildingName" : "Name",
            "level" : 3,
            "isHiring" : false,
            "personalCount" : 11,
            "maxNeededPersonalCount" : 14,
            "location" : 
            {
                "lat" : 51.42069,
                "lng" : 9.42069
            },
            "address" : "Auf der Straße 3, 42069 Stadt",
            "assignedControlCenterID" : "<int|null>"
        }
        ```
    
    * **Code:** 200 <br />
        **Content:** 
        ```javascript 
        [ 
            {
                "userBuildingID" : 43,
                "buildingType": 1,
                "userBuildingName" : "Name",
                "level" : 3,
                "isHiring" : false,
                "personalCount" : 18,
                "maxNeededPersonalCount" : 12,
                "location" : 
                {
                    "lat" : 51.42069,
                    "lng" : 9.42069
                },
                "address" : "Auf der Straße 3, 42069 Stadt",
                "assignedControlCenterID" : "<int|null>"
            },
            {
                "userBuildingID" : 44,
                "buildingType": 2,
                "userBuildingName" : "Name",
                "level" : 1,
                "isHiring" : true,
                "personalCount" : 9,
                "maxNeededPersonalCount" : 18,
                "location" : 
                {
                    "lat" : 52.53251,
                    "lng" : 6.4251
                },
                "address" : "Auf dem Weg 52, 95241 Ort",
                "assignedControlCenterID" : "<int|null>"
            }
        ]
        ```

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/userBuildings",
            dataType: "json",
            type : "GET",
            success : function(r) {
              console.log(r);
            }
        });
    ```
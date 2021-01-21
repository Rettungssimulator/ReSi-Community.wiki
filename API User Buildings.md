**/api/userBuildings/**
----
  Gibt Liste mit Gebäuden des Spielers zurück
    
* **URL**

  /api/userBuildings/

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
            "location" : 
            {
                "lat" : 51.42069,
                "lng" : 9.42069
            },
            "address" : "Auf der Straße 3, 42069 Stadt"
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
                "location" : 
                {
                    "lat" : 51.42069,
                    "lng" : 9.42069
                },
                "address" : "Auf der Straße 3, 42069 Stadt"
            },
            {
                "userBuildingID" : 44,
                "buildingType": 2,
                "userBuildingName" : "Name",
                "level" : 1,
                "isHiring" : true,
                "location" : 
                {
                    "lat" : 52.53251,
                    "lng" : 6.4251
                },
                "address" : "Auf dem Weg 52, 95241 Ort"
            }
        ]
        ```

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/userDepartments",
            dataType: "json",
            type : "GET",
            success : function(r) {
              console.log(r);
            }
        });
    ```
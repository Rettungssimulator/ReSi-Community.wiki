**/api/buildings/**
----
  Gibt Liste mit Gebäudentypen zurück
    
* **URL**

  /api/buildings/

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
            "buildingID"       : 1,
            "buildingName"     : "Feuerwache",
            "buildingCategory" : "department",
            "description"      : "Stellplatz für Feuerwehrfahrzeuge",
            "organisationID"   : 1,
            "organisationName" : "Feuerwehr",
            "defaultPersonal"  : 12,
            "defaultMuenzen"   : 75000,
            "defaultMarken"    : 10,
            "maxLevel"         : 3,
            "markerName"       : "fireDepartment",
            "canGenerate"      : true
        } 
        ```
    
    * **Code:** 200 <br />
        **Content:** 
        ```javascript 
        [ 
            {
                "buildingID"       : 1,
                "buildingName"     : "Feuerwache",
                "buildingCategory" : "department",
                "description"      : "Stellplatz für Feuerwehrfahrzeuge",
                "organisationID"   : 1,
                "organisationName" : "Feuerwehr",
                "defaultPersonal"  : 12,
                "defaultMuenzen"   : 75000,
                "defaultMarken"    : 10,
                "maxLevel"         : 3,
                "markerName"       : "fireDepartment",
                "canGenerate"      : true
            } 
        ]
        ```

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/buildings",
            dataType: "json",
            type : "GET",
            success : function(r) {
              console.log(r);
            }
        });
    ```
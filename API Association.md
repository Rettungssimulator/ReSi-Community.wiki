**/api/association/**
----
Gibt Details zu einem Verband zurück.

Details wie `associationSharedBuildings` und `associationMuenzenBank` sind nur für Verbandsmitglieder auslesbar.

* **URL**

  /api/association/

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
        associationID : 14,
        associationName : "Verbands Name",
        associationMuenzenTotal : 29852010,
        associationMuenzenBank : null,
        associationSharedBuildings : [
          {
            userBuildingID : 700,
            buildingType : 4,
            userBuildingName : "Gebäude Name",
            location : {"lat": 51.2512521, "lng": 16.275631},
            address : "Addresse"
          }
        ],
        associationUsers : [
          {
            userName : "Spieler Name",
            associationRoleID : 4,
            isOnline : false
          }
        ],
        associationUserRoles : [
          {
            roleID : 1,
            roleName : "Admin"
          },
          {
            roleID : 2,
            roleName : "Co-Admin"
          }
        ]
    } 
    ```

* **Sample Call:**

    ```javascript
    $.ajax({
        url: "/api/association",
        dataType: "json",
        type : "GET",
        success : function(r) {
          console.log(r);
        }
    });
    ```
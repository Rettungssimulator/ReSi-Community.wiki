**/api/user/**
----
  Gibt Details zum Benutzeraccount zurück
    
* **URL**

  /api/user/

* **Authentication:**

    `Authenticated`
    
    `Not Blocked`

* **Method:**
  
  `GET` 
  
*  **URL Params**

   None
   

* **Data Params**

  None

* **Success Response:**

    * **Code:** 200 <br />
    **Content:**
    ```javascript 
    { 
        userID : 14,
        userName : "Spielername",
        muenzen : 250000,
        muenzenTotal : 550000,
        marken : 15,
        usesDarkMode : true,
        associationID: null,
        toplistRank: 43
    } 
    ```

* **Sample Call:**

    ```javascript
    $.ajax({
        url: "/api/user",
        dataType: "json",
        type : "GET",
        success : function(r) {
          console.log(r);
        }
    });
    ```
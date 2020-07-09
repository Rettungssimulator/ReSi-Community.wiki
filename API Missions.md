**/api/missions/**
----
  Gibt die Details eines oder aller möglichen Einsätze im Spiel zurück
    
* **URL**

  /api/missions/

* **Authentication:**

    `None`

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
    [
        { 
            id : 0,
            name : "Mülleimerbrand",
            firevalue : 300,
            credits : 600,
            icon : "fire",
            neededVehicles : 
                {
                    LF : 1
                },
            maxCalls : 1,
            calls: ["0", "1"]
        } 
    ]
    ```
       
    * **Code:** 200 <br />
    **Content:** 
    ```javascript 
        { 
            id : 4,
            name : "Straße unter Wasser",
            firevalue : 350,
            credits : 700,
            icon : "streetFlood",
            neededVehicles : 
                {
                    LF : 1
                },
            maxCalls : 1,
            calls: ["3", "18"]
        } 
        ```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/missions",
            dataType: "json",
            type : "GET",
            data: {
              "id": 4
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
**/api/missions/**
----
  Returns all Missions
    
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
           "id": 0,
           "name": "Mülleimerbrand",
           "icon": "binFire",
           "maxCalls": 1,
           "fireValue": 107,
           "duration": 135,
           "credits": 900,
           "maxCredits": 1500,
           "neededVehicles": {
             "lf": 1
           },
           "calls": [
             0,
             1
           ],
           "poi": 10,
           "needsPOI": false,
           "radioMessageProbability": 10
        }
    ]
    ```
       
    * **Code:** 200 <br />
    **Content:**
    (example not up to date)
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
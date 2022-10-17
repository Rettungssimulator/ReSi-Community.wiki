**/api/sendCustomMissionLog/**
----
  Creates an custom Mission Log
* **URL**

  /api/sendCustomMissionLog/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
    
  `message=[string]`

  `userMissionID=[int]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success"}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/sendCustomMissionLog",
            dataType: "json",
            type : "POST",
            data: {
              "message": "Dies ist eine Nachricht",
              "userMissionID": 7
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
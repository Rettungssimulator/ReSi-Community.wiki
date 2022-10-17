**/api/shareMission/**
----
  Shares userMission in association

* **URL**

  /api/shareMission/

* **Authentication:**

  `Logged in`

  `Not Blocked`

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

  **Required:**

  `userMissionID=[integer]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/shareMission",
            dataType: "json",
            type : "POST",
            data: {
              "userMissionID": 43
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
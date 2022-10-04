**/api/deauthenticate/**
----
  Deauthenticates User and kills session

* **URL**

  /api/deauthenticate/

* **Authentication:**

    `Authenticated`
    

* **Method:**
  
  `GET` 
  
*  **URL Params**

   None

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/deauthenticate",
            type : "GET",
            dataType: "json",
            success : function(r) {
              console.log(r);
            }
        });
    ```
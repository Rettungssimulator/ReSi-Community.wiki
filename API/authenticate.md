**/api/authenticate/**
----
  Executes Login for user and starts Session

* **URL**

  /api/authenticate/

* **Authentication:**

    `None`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `username=[string]` OR `username=[mail]` 
     
  `password=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/authenticate",
            dataType: "json",
            type : "POST",
            data: {
              "username": "username@example.com",
              "password": "superSavePassword"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
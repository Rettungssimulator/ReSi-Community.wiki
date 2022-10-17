**/api/joinAssociation/**
----
  Joins current association if allowed to
* **URL**

  /api/joinAssociation/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `GET` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**

  `associationID=[integer]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success"}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/joinAssociation",
            dataType: "json",
            type : "POST",
            data: {
              "associationID": 15
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
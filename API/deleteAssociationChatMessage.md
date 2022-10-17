**/api/deletesAssociationChatMessage/**
----
  Deletes association chat message
* **URL**

  /api/deletesAssociationChatMessage/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
    
  `associationChatMessageID=[integer]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success"}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
  * **Code:** 402 PAYMENT REQUIRED <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/deleteAssociationChatMessage",
            dataType: "json",
            type : "POST",
            data: {
              "associationChatMessageID": 5
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
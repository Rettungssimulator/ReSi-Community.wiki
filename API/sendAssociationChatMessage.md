**/api/sendAssociationChatMessage/**
----
  Sends an associationChatMessage
* **URL**

  /api/sendAssociationChatMessage/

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
            url: "/api/sendAssociationChatMessage",
            dataType: "json",
            type : "POST",
            data: {
              "message": "Dies ist eine Nachricht"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
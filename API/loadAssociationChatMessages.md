**/api/loadAssociationChatMessages/**
----
  Returns old associationChatMessages based on parameters
* **URL**

  /api/loadAssociationChatMessages/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
* **URL Params**

   None

  * **Data Params**

     **Required:**
    
    `lastAssociationChatMessageID=[int]`
  
    `amount=[int]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success", data: {amount: 1, messages: {<messageArrays>}}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
  
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/loadAssociationChatMessages",
            dataType: "json",
            type : "POST",
            data: {
              "lastAssociationChatMessageID": 200,
              "amount": 3
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
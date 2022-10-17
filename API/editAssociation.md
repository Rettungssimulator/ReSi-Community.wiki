**/api/editAssociation/**
----
  Various API Endpoints for editing association
* **URL**

  /api/editAssociation/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**

    `action=["editDescription|editShortDescription|editRules|editEntryRestriction"]`

    `value=[string|int]`
     
   **Optional**
    
    None   

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success"}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/editAssociation",
            dataType: "json",
            type : "POST",
            data: {
              "action": "editDescription",
              "value": "Text"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
    ```javascript
        $.ajax({
            url: "/api/editAssociation",
            dataType: "json",
            type : "POST",
            data: {
              "action": "editEntryRestriction",
              "value": 1
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
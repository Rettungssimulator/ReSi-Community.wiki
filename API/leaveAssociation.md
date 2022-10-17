**/api/leaveAssociation/**
----
  Leaves current association
* **URL**

  /api/leaveAssociation/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `GET` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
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
            url: "/api/leaveAssociation",
            dataType: "json",
            type : "GET",
            success : function(r) {
              console.log(r);
            }
        });
    ```
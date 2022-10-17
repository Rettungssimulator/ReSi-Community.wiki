**/api/manageAssociationUser/**
----
  Various API Endpoints for user management in association
* **URL**

  /api/manageAssociationUser/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**

    `action=["assignRole","kick","changeOwner"]`
    
    `managedUserName=[string]`
  
   **Optional**
    
    `associationUserRoleID[integer]`   

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success"}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/manageAssociationUser",
            dataType: "json",
            type : "POST",
            data: {
              "action": "assignRole",
              "managedUserName": "Peter",
              "associationUserRoleID": 4
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```    
    ```javascript
        $.ajax({
            url: "/api/manageAssociationUser",
            dataType: "json",
            type : "POST",
            data: {
              "action": "kick",
              "managedUserName": "Peter",
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
    
    ```javascript
            $.ajax({
                url: "/api/manageAssociationUser",
                dataType: "json",
                type : "POST",
                data: {
                  "action": "changeOwner",
                  "managedUserName": "Peter",
                },
                success : function(r) {
                  console.log(r);
                }
            });
        ```
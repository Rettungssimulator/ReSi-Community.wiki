**/api/vehicleCategories/**
----
  Gets Vehicle Categories
    
* **URL**

  /api/vehicleCategories/

* **Authentication:**

    `Authenticated`
    
    `Not Blocked`

* **Method:**
  
  `GET` 
  
*  **URL Params**

   **Optional:**
 
   `format=["js"]`
   

* **Data Params**

  None

* **Success Response:**

    * **Code:** 200 <br />
        **Content:** 
        ```javascript 
        {
            "lf": {
                "name":"Löschgruppenfahrzeug",
                "ids": [1,2,3,4,5,6,21,22,23,24,25,26,27,28,29,30],
                "roles": ["tlf", "hlf"]
            },
            "tlf": {
                "name":"Tanklöschfahrzeug",
                "ids": [9,10,11,12,13,14,15,16,17,18,19,20,35,36,37,38],
                "roles": []
        }
        ```
    
    * **Code:** 200 <br />
        **Content:** 
        ```javascript 
        let vehicleCategories = {
            "lf": {
                "name":"Löschgruppenfahrzeug",
                "ids": [1,2,3,4,5,6,21,22,23,24,25,26,27,28,29,30],
                "roles": ["tlf", "hlf"]
            },
            "tlf": {
                "name":"Tanklöschfahrzeug",
                "ids": [9,10,11,12,13,14,15,16,17,18,19,20,35,36,37,38],
                "roles": []
        };
        ```

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/vehicleCategories",
            dataType: "json",
            type : "GET",
            success : function(r) {
              console.log(r);
            }
        });
    ```
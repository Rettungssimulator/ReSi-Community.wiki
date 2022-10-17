**/api/address/**
----
  Returns Address nearest to given Lat-/ Longitude
    
* **URL**

  /api/address/

* **Authentication:**

    `Authenticated`
    
    `Not Blocked`

* **Method:**
  
  `GET` 
  
*  **URL Params**

   **Required:**
 
   `lat=[float]`
   
   `lng=[float]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `Address String`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/address",
            dataType: "json",
            type : "GET",
            data: {
              "lat": 51.42069,
              "lng": 9.69420
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
**/api/createCourse/**
----
  Creates an userCourse and assigns userPersonal
* **URL**

  /api/createCourse/

* **Authentication:**

    `Logged in`
    
    `Not Blocked`
    

* **Method:**
  
  `POST` 
  
*  **URL Params**

   None

* **Data Params**

   **Required:**
   
  `courseID=[integer]` 
  
  `userBuildingID=[integer]` 
  
  `userPersonalIDs=[integer array]` 
  
  `currency=["marken" / "muenzen"]`
  

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ status : "success", userCourseID : ${newUserCourseID} }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`
    
  * **Code:** 402 PAYMENT REQUIRED <br />
    **Content:** `{ status : "error", msg : {title: "Fehler Titel", content: "Fehler Text"} }`

* **Sample Call:**

    ```javascript
        $.ajax({
            url: "/api/createCourse",
            dataType: "json",
            type : "POST",
            data: {
              "courseID": 1,
              "userDepartmentID": 123,
              "userPersonalIDs": [3,56,389],
              "currency": "muenzen"
            },
            success : function(r) {
              console.log(r);
            }
        });
    ```
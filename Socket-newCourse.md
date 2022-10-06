**newCourse**
----
Wird ausgeführt, wenn ein Lehrgang erstellt wird
* **Event**

  `newCourse`

* **Event Receive Content**

   ```json
    {
      "userCourseID": "57",
      "courseID": "2",
      "courseName": "Gefahrgut",
      "userDepartmentID": "31",
      "countUserCoursePersonal": 3,
      "countUserCoursePersonalOnArrival": 0
    }
   ```

*  **Client Example**

   ```javascript
   socket.on("newCourse", (courseObject) =>{   
    console.log(`
       UserCourse with ID ${courseObject.userCourseID}
       with courseID ${courseObject.courseID}
       courseName ${courseObject.courseName}
       userDepartmentID ${courseObject.userDepartmentID}
       countUserCoursePersonal ${courseObject.countUserCoursePersonal}
       countUserCoursePersonalOnArrival ${courseObject.countUserCoursePersonalOnArrival}
    `);
   });
   ```
**newCourse**
----
  Emitted whens server registers a new course
* **Event**

  `newCourse`

* **Event Receive Content**

   ```json
    {
      "userCourseID": 57,
      "courseID": 2,
      "courseName": "Gefahrgut",
      "userDepartmentID": 31,
      "countUserCoursePersonal": 3,
      "countUserCoursePersonalOnArrival": 0
    }
   ```

* **Server Example**

  ```php
  //Create new userCourse
  $userCourse = UserCourse::createNew(2, 37, 21, array(324,745,8654));
  //Following actions appear automatically in the createNew()
  
  //Create user
  $user = User::fromUserID($userCourse->getUserID());

  //Create ReSiSocket
  $socket = ReSiSocket::getInstance();

  //Get SocketID of User
  $userSocketCode = $user->getSocketID();

  //Emit Course Status update as Array to user with $userSocketID
  $socket->emitNewCourse($userSocketCode, $userCourse->toNewCourseArray());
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
**courseStatus**
----
  Emitted when server registers a course changing status
* **Event**

  `courseStatus`

* **Event Receive Content**

   ```json
    {
      "userCourseID": 505,
      "userCoursestatus": 3,
      "statusColorID": 2,
      "statusText": "Aktiv",
      "finishTimestampUNIX": 1269540
    }
   ```

* **Server Example**

  ```php
  //Create userCourse
  $userCourse = UserCourse::fromID(14)
  
  //Create user
  $user = User::fromUserID($userCourse->getUserID());

  //Create ReSiSocket
  $socket = ReSiSocket::getInstance();

  //Get SocketID of User
  $userSocketCode = $user->getSocketID();

  //Emit Course Status update as Array to user with $userSocketID
  $socket->emitCourseStatus($userSocketCode, $userCourse->toCourseStatusArray());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("courseStatus", (courseStatusObject) =>{   
    console.log(`
       Course with ID ${courseStatusObject.userCourseID}
       changed Status to ${courseStatusObject.userCoursestatus}
       with Status color ID ${courseStatusObject.statusColorID}
       and Status text ${courseStatusObject.statusText}
       The Finish time only exists in Status 3+4: ${courseStatusObject.finishTimestampUNIX}
    `);
   });
   ```
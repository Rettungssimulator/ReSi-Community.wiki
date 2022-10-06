**courseStatus**
----
  Emitted when server registers a course changing status
* **Event**

  `courseStatus`

* **Event Receive Content**

   ```json
    {
      "userCourseID": "505",
      "userCoursestatus": 3,
      "statusColorID": 2,
      "statusText": "Aktiv",
      "finishTimestampUNIX": 1269540
    }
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
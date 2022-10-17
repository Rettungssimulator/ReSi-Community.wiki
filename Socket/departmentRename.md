**departmentRename**
----
  Emitted when user changes department Name
* **Event**

  `departmentRename`

* **Event Receive Content**

   ```json
    {
      "userDepartmentID": 34,
      "userDepartmentName": "FW DD 14"
    }
   ```

* **Server Example**

  ```php
  //Create user
  $user = User::fromUserID(14);

  //Create ReSiSocket
  $socket = ReSiSocket::getInstance();

  //Get SocketID of User
  $userSocketCode = $user->getSocketID();

  //Emit Vehicle Details of new UserVehicle to user with $userSocketID
  $socket->emitDepartmentRename($userSocketCode, array("userDepartmentID" => 34, "userDepartmentName" => "FW DD 14"));
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("departmentRename", (departmentObject) =>{   
    console.log(`
       User changed name of ${departmentObject.userDepartmentID}
       to ${departmentObject.userDepartmentName}
    `);
    //Change Department Name in Department List
   });
   ```
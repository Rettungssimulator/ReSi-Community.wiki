**markenUpdate**
----
  Emitted when amount of Marken changed
* **Event**

  `markenUpdate`

* **Event Receive Content**

   `string`

* **Server Example**

  ```php
  //Create user
  $user = User::fromUserID(14);

  //Create ReSiSocket
  $socket = ReSiSocket::getInstance();

  //Get SocketID of User
  $userSocketCode = $user->getSocketID();

  //Emit Vehicle Details of new UserVehicle to user with $userSocketID
  $socket->emitDepartmentBuy($userSocketCode, $user->getMarken());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("markenUpdate", (marken) =>{   
    console.log(`
       Users Marken Balance changed to
       ${marken}
    `);
    //Add Department to Department List
   });
   ```
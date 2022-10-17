**muenzenUpdate**
----
  Emitted when amount of Muenzen changed
* **Event**

  `muenzenUpdate`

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
  $socket->emitDepartmentBuy($userSocketCode, $user->getMuenzen());
  ``` 
  
*  **Client Example**

   ```javascript
   socket.on("muenzenUpdate", (muenzen) =>{   
    console.log(`
       Users Muenzen Balance changed to
       ${muenzen}
    `);
    //Add Department to Department List
   });
   ```
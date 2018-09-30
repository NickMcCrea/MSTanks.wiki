In MSTank, clients communicate with the server via TCP. Each TCP message is structured as an array of bytes. The first byte signifies the type of message, and allows the receiver to determine how the rest of the message should be parsed. 

For most of the messages below, no further message arguments are required, and the entire message consists only of the message type.


   ```c#
    test = 0,
    createTank = 1,
    despawnTank = 2,
    fire = 3,
    forward = 4,
    reverse = 5,
    left = 6,
    right = 7,
    stop = 8,
    turretLeft = 9,
    turretRight = 10,
    stopTurret = 11,
    objectUpdate=12,
```

Where the message requires parameters (e.g. createTank, which requires a "Name" argument), this is structured as a JSON object.


So, for example, when sending the request to the server to create your tank, you'll send a byte array consisting of a byte of value 1, followed by a byte encoding of whatever the appropriate JSON object is.


```c#
string json = JsonConvert.SerializeObject(new { Name = name});
byte[] clientMessageAsByteArray = Encoding.ASCII.GetBytes(json);

//helper method to insert a byte at the start of an existing byte array
AddByteStartOfToArray(clientMessageAsByteArray, (byte)NetworkMessageType.createTank);
```


# Messages 

0. Test

1. Create Tank 
* {"Name":"YourName"}

2. Despawn Tank

3. Fire

4. Forward

5. Reverse

6. Left

7. Right

8. Stop

9. Turret Left

10. Turret Right

11. Stop Turret

12. Object State Update
* {"Name":"NickBot","Type":"Tank","X":-46.210533142089847,"Y":9.048311233520508,"ForwardX":0.0,"ForwardY":0.0,"Heading":268.08856201171877,"TurretHeading":88.5303955078125,"TurretForwardX":0.0,"TurretForwardY":0.0,"Health":10,"Ammo":9}}}} 



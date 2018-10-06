In MSTank, clients communicate with the server via TCP. Each TCP message is structured as an array of bytes. 

**The first byte signifies the type of message**, and allows the receiver to determine how the rest of the message should be parsed. 

**The second byte tells us the length of any JSON payload that follows.** Where the message requires parameters (e.g. createTank, which requires a "Name" argument), this is structured as a JSON object. Object state updates (sent from server to clients), contain a JSON payload with information about the game object in question (e.g. tank, ammo pickup etc).





So, for example, when sending the request to the server to create your tank, you'll send a byte array consisting of a byte of value 1, followed by a byte encoding of whatever the appropriate JSON object is.


```c#
string json = JsonConvert.SerializeObject(new { Name = name});
byte[] clientMessageAsByteArray = Encoding.ASCII.GetBytes(json);

//helper method to insert a byte at the start of an existing byte array
AddByteStartOfToArray(clientMessageAsByteArray, (byte)NetworkMessageType.createTank);
```


# Messages 

The spreadsheet below contains all in-game messages, and gives all relevant information about their structure.

Blue messages are commands from the client to the server. Red messages are informational and send from server to clients.

[Message Structures](https://docs.google.com/spreadsheets/d/e/2PACX-1vTAs1sTMQD3DyNkj1jm9F_SVOQPsusqyOFYTe1Qf37Sg2HAy8ZG5vIsw2USCp680RndO4crynNAcP7d/pubhtml)

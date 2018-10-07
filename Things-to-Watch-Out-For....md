## Signed vs Unsigned Bytes

The server is written in C#, and by default bytes in C# are unsigned. 

Java is the opposite. If you are writing a client in a language which has signed bytes by default, you will need to be wary. The length byte on messages with large payloads (Game Object Update messages -message type 18), will generally be more than 127, which will cause issues....see the java sample to see how to deal with this - you basically have to unsign your byte, or wrap the value. 

## Negative ID values 

Unity uses negative values for the ID of any objects which are spawned via code (rather than placed in the scene via the editor). Therefore, most of the game objects in MS Tanks have IDs which are negative. Don't be alarmed, it's not some parsing error. This is normal.
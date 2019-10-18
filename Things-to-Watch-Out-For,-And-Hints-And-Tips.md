## Signed vs Unsigned Bytes

The server is written in C#, and by default bytes in C# are unsigned. 

Java is the opposite. If you are writing a client in a language which has signed bytes by default, you will need to be wary. The length byte on messages with large payloads (Game Object Update messages -message type 18), will generally be more than 127, which will cause issues....see the java sample to see how to deal with this - you basically have to unsign your byte, or wrap the value. 

## Negative ID values 

Unity uses negative values for the ID of any objects which are spawned via code (rather than placed in the scene via the editor). Therefore, most of the game objects in MS Tanks have IDs which are negative. Don't be alarmed, it's not some parsing error. This is normal.

## Server Spamming

Don't spam the server. Each client has a dedicated listening thread on the server. Each listening thread reads one message, then sleeps for a short period. So make sure you're not spamming - all you're doing is building up a queue of messages that the server won't get through. 

Note that spamming will also only disadvantage you - the listening threads of other clients will be unaffected.

## Non Deterministic Movement

Even though you can ask the server to move you 20 forward, you don't know you'll be where you think you'll be - there could be someone in your way, or a wall, or you could be hit by a projectile that changes your trajectory.

Always be checking your latest update state and correct your plans accordingly.

## Names format 

The name format for tanks is as follows > _team_name_:_tank_name_
if you try to spawn a bot without a team name no tank bot will be spawned

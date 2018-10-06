1. Download the MSTanks executable for your preferred platform. The executable is the game server, and you can run it locally whilst you develop your bot AI. Check you can run the game, spawn a few dummy tanks and try the camera controls. **Full list of controls is in the wiki.** 

2. Look at some of the sample code, showing how to connect to MSTanks and communicate with it. There are several implementations of simple bots which connect to the game, create a tank, and issue some basic commands. These templates show you explicitly how to handle some of of the trickier aspects of TCP communication. If you need help, shout! 

3. Read this wiki, understand the API available to you. **Pay especially close attention to the page detailing the message layout.** - [Found Here](https://docs.google.com/spreadsheets/d/e/2PACX-1vTAs1sTMQD3DyNkj1jm9F_SVOQPsusqyOFYTe1Qf37Sg2HAy8ZG5vIsw2USCp680RndO4crynNAcP7d/pubhtml) as well as on the message structure wiki page.

4. First step is to write some code to connect with the server. You'll need a TCP client in your chosen language. If you send a "test" message (byte with value of 0 - see the networking message page for all message codes), the server will send one backs, so that's a good first challenge to solve.

5. Try spawning a tank using the CreateTank message, with the expected JSON payload.

6. Issue some movement / firing commands.

7. Make sure you can receive and parse the game object state messages the server will periodically send you. They'll tell you all about the objects in your cone of vision.

8. Once you can connect successfully, issue basic commands, and understand the game state being sent to you, the next challenge is to make sure you can move where you want and look where you want. Some basic maths required, look at the samples for some guidance, or come ask :-)

9. Once you can control your tank and get it to go where you want, you're well on the way to building a winning bot! Everything else is in the realms of tactics / strategy.

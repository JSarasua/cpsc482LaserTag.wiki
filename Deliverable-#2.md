Nerf Wars

Deliverable #2

Team: Shannon Beck, Jonathan Sarasua, CJ Kremm, Aaron Adolphsen

Executive Summary

Nerf guns are a fun and harmless way to play around with a group of friends. This application would turn Nerf battles into a real game with definitive winning and losing teams.  By using conductive threading to determine when player is hit and LED strips to display health, players will be able to feel like they are in a videogame with their friends.  A central hub will track who is in the game and give teams bragging rights by declaring a winner.

System Description

Software
First the server will be started, followed by the vests. The program on the vests will start up by initializing health to 100 and attempt communication with the server by sending a 3 Byte message. The first Byte is an identifier. The second is a duplicate of the first Byte. The third byte is all 0s meaning the vest wants to be added to the game. The server will respond after 1 minute with a string containing all of the vests's identifiers to let everyone know whose in the game. While waiting on the server communication, an LED will flash. Once communication is established, a "Ready" sound will be made. When everyone is connected, a broadcast from the server will be made asking everyone to "Ready Up" by pressing a button on the vest. Once everyone has "Readied up," a countdown will start. After the countdown, the game begins. The vest will wait until an interrupt occurs when a nerf bullet hits the vest. Once the vest is hit, the health will drop accordingly and change the LED health bar to match. A sound will also occur to tell you when you've been hit. When the health drops to 0, a radio signal will be sent to the server to record and relay the information to the opposing team. When everyone on a team is dead, the server will broadcast that the game is over. The vests will let everyone know who has won. To reset the game, a button will be pushed on the server.

State Machine
Server State Machine - https://drive.google.com/file/d/0B5zG-d2GubshRmFwQ0FSOC14NW8/view?usp=sharing
Vest State Machine - https://drive.google.com/file/d/0B5zG-d2GubshNVNDV1VzX1JHamM/view?usp=sharing

Hardware

Hardware Parts:
- Conductive wire:
- Metallic tape:
- Wireless Receiver: 
- LEDs:
- Speaker:
- Nerf gun:
- Nerf bullets:

Demo

Resources
#  Welcome to the CatTeleportMod-Fabric wiki!
## What is it?
* CatTeleportMod (or CTPMod) is a simple fabric modification for Minecraft. Its purpose is to manage reconnection time to automate teleportation using cat-powered contraptions.
## How to use?
There are 4 small commands, with wich you can operate the mod:
* **&add {PointName} {timeStartPeriod}-{timeEndPeriod}**
> this command creates a Point (like in minimap mods) with a name and time frames you choose.
* **&del {PointName}**
> this command deletes Point with exact name, if there is one.
* **&list**
> this command print out the list of existing Points with their timeframes.
* **&tp {PointName}**
> the most important command here. When you send it in the chat, you will be immediately disconnected from the server you are on. After the time period you wrote as "timeStartPeriod", you will be automatically connected back to the server.
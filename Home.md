Welcome to the tcp-chat-server wiki!

User can connect to this server using telnet
e.g. telnet 54.214.141.106 5000

Following command are supported by the server

* "**/rooms**"
List down all available chat rooms with current users count
* "**/join [room name]**"
User can join a room given its name.
* "**/create_room [room name]**"
User can create a room by giving a name
* "**/delete_rooom [room name]**"
A chat room can be deleted by it's creator only (all users are kicked out of chat room if a room is deleted)
* "**/leave**"
User can leave a room by using this command. (creator of the room can also leave the room and join it later or delete it using delete_room command)
* "**/quit**"
Use to disconnect
* "**/poke|ping|private [username] [Message(optional)]**"
Use to send private message to a user

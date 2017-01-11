### Clients
To communicate with the server it is **strongly** recommended that you use [this client](https://github.com/zwimer/Pi-File-Client) as it was designed for this server.

### Special symbols
1. The & sign.
	- When this sign is prepended to any command, the server will run this command in a separate thread.
	- Currently, if you use this symbol, the command will not give any reply other than noting that a new thread has been created for this process.
		- A command may initiate communications with the client on it's own, it is *not* prohibited and thus the command may still reply, but it will not use the default interface as well if it threads.

### Developers:
For an explanation of how to create commands, click [here] (https://github.com/zwimer/Pi-File-Server/wiki/Developer-notes#commands)
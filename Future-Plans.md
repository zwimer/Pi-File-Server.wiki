# Future plans

## Improvements

- Order jobs
- Fork child, have it wait for child, then remove all
- Read currently assumes the file exists when it is called and assumes user in user list
- getWriteAccess throw error if already have
- Do something about multiple simultanious access' to the same file by the same user
	- Either restrict it, or allow it
	- Currently access is on / off
		- Meaning if two different threads get access, then one gives it up, it gives it up for both

## Client

- Can thread
- One file per command

## Privileges abstract class

- Sub-classes
	- Command
	- User
	- File

## Files

- Size limit
- Limit number of files
- Must record which user is owner

## Server/Client interaction

- Handshake on connect
	- If no handshake, display info to user about nc ip > e.zip; unzip, make 
	- RSA handshake keys if handshake is accepted
- Client's packet to server will contain a thread bool
	- Server will start the command in another thread if it is set
		- Limit number of threads
- Packets must be able to tell the server which thread they are being sent to
- Timeout logout?

## Possible commands

- cmds, fetch, send, login, newUser, create rsa, hide, unhide
- zip, unzip
	- Must affect size used
- Commands which require higher privilege levels
	- chmod, sudo, resetSizeLimit

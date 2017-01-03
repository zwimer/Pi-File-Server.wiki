## Files:

- Max of 2<sup>24</sup> files
- Named file: UserList (not a safe file!)
	- Only protection: a mutex for writing!
	- Reading only access is not allowed!
- Two named files: "FileList" and "LogFile", both of which must have this protection!
- User created files allowed
- FileList file must have
	- Line 1 = FileList
	- Line 2 = logFile
	- Other files each on their own line
	- This file maps an index (line number) to a filename.
	- Whenever a file is added to this list:
		- Everything in Section 2 must be initalized, and set up with the writer as the creator	
		- Only after this can ownership of this file be given up!
	- Each file must always end with a '\n'
- UserList
	- Line 1 = name of master process
	- Other users each on their own line
	- This file maps an index (line number) to a username.
- File names restrictions
	- MaxLength (TBD, will be determined by boost's named_mutex name length restrictions)
	- Anything disallowed by unix
	- Can't contain a 0 character
	- Can't contain newline
	- No duplicate names
	- Can't be empty

## Users:

- Max of users: 2<sup>4</sup>
- Could be named (TBD)
- Each has an Inter-proc-set<int> of file indicies
	- Lists the files the user currently has access to
	- Used to give up all access on disconnect

## Section 2
### For each file in FileList, and for FileList and UserList

- Names of everything below depend on the file index

1. Inter-proc-set<int>
	- List of user indicies
2. Inter-proc mutex
	- Synchronize set above
3. Inter-proc mutex for 
	- Locked to acquire (write) access
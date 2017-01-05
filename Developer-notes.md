## Commands
- Must subclass AbstractCommand in an equivalent manner to the following:
```c++
class MyCommand : public AbstractCommand < MyCommand > {
	...
};
```

## Threading
- Some basic infrastructure established
- Yet to make way for client to ask server to thread
- Yet to have threads set up a new connect so that the client can send data directly to the thread without interfering with the main thread
- Currently, threads cannot respond, this can be fixed once the above is setup
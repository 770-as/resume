Hooking Functions: read and connect
How to implement a software like Nagios ?
A main process creates subprocesses which send python scripts to separate logic of task from the monitoring tool.
If a task crashes, it doesn't compromise the system. There are also problems of concurrency each thread 
accessing the counter, we need a GIL. A daemon is a background process running continuously and autonomously
independent of any UI, GUI or logging. A non daemon process is stopped when the terminal is closed and start 
at boot-up. It provide reliability and isolatoin (own environment not being affected by user sessions). Implementation is through while(1) loop running a command like run_check with arguments and sleep. 
Low level socket API doesn't have url requests unless you handle http protocol of yourself. http protocol
is an app layer that runs on top of tcp/ip stack. When a client connects to your server sochet, the receiver a 
stream of bytes which need to be parsed and processed correctly to extract the url request. 








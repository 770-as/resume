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

design principle called Separation of Concerns:
    Conversion (The Function): The function (localtime_r) is concerned only with converting the raw, numeric, time-zone-agnostic data (time_t) into the standardized, time-zone-adjusted components (struct tm). It performs the math.
    Presentation (The Next Function): A separate function (strftime) is concerned only with taking the organized components from struct tm and formatting them into a specific string layout. It handles presentation.
When dealing with time, you need multiple, distinct outputs (year, month, day, hour, minute, second) that are all related to a single input (time_t).

The acl_t Structure
The acl_t type is an opaque data type. This means you generally do not interact with its internal members directly. Instead, you treat it as a handle or a container, and you use dedicated library functions (e.g., acl_get_file, acl_set_file) to manipulate the data inside
An acl_t structure represents the entire ACL associated with a file or directory. This list is composed of one or more individual entries.
2. The acl_entry_t Structure
Within the main acl_t list, permissions are stored in individual units called ACL entries. These entries are represented by the opaque type acl_entry_t.
Each entry typically contains three essential components:
    Qualifier (Who): Specifies the user ID (UID) or group ID (GID) this entry applies to.
    Tag (Type): Specifies the type of entry (e.g., ACL_USER, ACL_GROUP, ACL_OTHER, ACL_MASK).
    Permset (What): Specifies the actual permissions (read, write, execute) granted or denied to the qualifier.




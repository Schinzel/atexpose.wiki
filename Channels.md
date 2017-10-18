# Purpose

The purpose of a channel is to read incoming messages and to write outgoing responses.

# Available Channels

* CommandLineChannel - Reads from and writes to system out. 
* ScriptFileChannel - Input is a file with a set of requests. 
* ScheduledTask - Input is a request that is triggered at an interval. 
* ScheduledReport - Input is a request that is triggered at an interval. Output is an email sent. 
*  WebChannel - Input is a request sent to a port. Output is written to the same socket from where the request originated. 
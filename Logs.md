A logger has 
1. a type - Event or Error
2. a format - formats the output
3. a writer - writes the formatted output
4. optionally a crypto - it can be desirable to encrypt sensitive log data

The available formats are
1. JSON
2. Single line format - suitable for log entries 
3. Multi line format - easier to read for humans

The available writers are
1. System out - writes to system out
2. Mail - send the entry as an emial


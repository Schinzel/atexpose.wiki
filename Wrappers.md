# Purpose
The purpose of a wrapper is to wrap outgoing responses. 

# Available Wrappers
## CsvWrapper
A simple return with comma separated values. 

## WebWrapper
For wrapping responses to send to a browser. 
Sets HTTP response header. 
Handles
1. Static files. Examples: HTML, CSS, image files, JavaScript files.
2. POST and GET requests

Server side includes are supported for text files.
1. File includes. Syntax: `<!--#include file="header.html" -->`
2. Variables include. Syntax: `<!--#echo var="my_var" -->`
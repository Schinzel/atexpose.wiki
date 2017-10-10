AtExpose consists of:
* An API
* A set of dispatcher

* The API is defines the methods that can be invoke. 
* The dispatchers are responsible for receiving incoming requests, processing the requests and sending the response.

The main components of the API are 
1. Methods
2. Arguments
3. Data types


A dispatcher consists of
1. A channel - Receives the incoming messages and sends the response
2. A parser - Parses the incoming message
3. A wrapper - Wraps the response
4. Zero, one of multiple logs

![Object Diagram](https://docs.google.com/drawings/d/e/2PACX-1vRK1kiOCWuwzFy_dq8s3Xk0RWQO85wvDa_aGZxCZg3KVMUhDK1da-ctQknM4HtvVVeLlTWcHwC17X6_/pub?w=960&h=720)






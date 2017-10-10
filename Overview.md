AtExpose consists of:
* An API
* A set of dispatcher

The API is hold the exposed methods, arguments and data types.

The dispatchers are responsible for receiving incoming requests, processing the requests and sending the response.

A dispatcher consists of:
1. A channel - Receives the incoming messages and sends the response
2. A parser - Parses the incoming message
3. A wrapper - Wraps the response
4. Zero, one of multiple logs

![](https://docs.google.com/drawings/d/18zt7IFgz5me7BNJbJP1OivoQhMA7reeDlK6zoP3TLiw/edit?usp=sharing)






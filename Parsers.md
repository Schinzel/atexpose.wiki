# Purpose
The purpose of a parser is to parse incoming messages.

# Available Parsers

## TextParser
`doSomething 123, "monkey"`

## UrlParser
`doSomething?arg1=123&arg2=monkey`

## JsonRpcParser
`{"method": "doSomething", "params": {"arg1": 123, "arg2": monkey}}`
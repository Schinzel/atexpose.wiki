## Features added for next release
- API requests prefixed with `api` instead of `call`
- Aliases are no longer supported
- Data types `Float` and `JSONObject` are no longer supported

## 0.9.39
_2020-10-22_
- Upgraded dependencies 

## 0.9.38
_2020-01-03_
- Upgraded dependencies 

## 0.9.37
_2019-07-25_
- Added validation required argument count of exposed methods
- Upgraded dependencies 
- Removed unused dependency common-codec
- Bug fix: using unnamed arguments caused error

## 0.9.36
_2017-11-13_
- Exposed method `startTime`. Returns time in UTC and Swedish time. 

## 0.9.35
_2017-11-05_
- WebWrapper. Include files can contain other include files which in turn can contain other include files and so on.

## 0.9.34
_2017-10-31_
- Basic-utils 1.31
- Can set custom 404 page
- ScheduledTask/Report builder: `zoneId` -> `timeZone`
- AtExpose. New method: `start(Iterable<IDispatcher> dispatchers)`
- API. New method for more concise code: `addArgument(Sring name, DataType dataType, String description)`

## 0.9.33
_2017-10-19_
- Added exposed method `startTime` which returns the time the instance was started.

## 0.9.32
_2017-10-16_
- Dispatchers are built using stand alone builders instead of mainly metods or chained builders in main @Expose class. As such several methods has been removed from AtExpose, for example `startCli` and `getWebServerBuilder`. A set of factory classes has been added, for example `CliFactory` and `ScheduledTaskFactory`.

## 0.9.31
_2017-10-04_
- Basic-utils 1.30
- Bug fix: Handles calls from browser sync

## 0.9.30
_2017-09-15_
- Basic-utils 1.29

## 0.9.29
_2017-09-15_
- Basic-utils 1.28
- Logging
    - Bug fix: execution time is now reported correctly
    - Bug fix: `addEventLogger` and `addErrorLogger` previously exchanged `logFormatter` and `logWriter` when exposed. 
    - `logFormatter` and `logWriter` are now derived on their enum names rather than their class names.
    - Default logFormatter is now json
    - Default logWriter is now system_out
    - `LogFormatterFactory` and `LogWriterFactory` methods changed from `getInstance` to `create`

## 0.9.28
_2017-08-08_
- Basic-utils 1.26
- Scheduled Tasks
    - Now supports time zones
    - `addTask` renamed to `addMinuteTask`

## 0.9.27
_2017-07-12_
- Can now attach properties with thrown exceptions.

## 0.9.26
_2017-07-10_
- New basic-utils version 1.24
- Text parser: text qualifier is now single quote instead of double quote
- `AtExpose.expose` added for conciser set ups. 
- AWS Simple Queue Service supported
    - `JsonRpcParser` added - Parses [JSON-RPC 2.0](http://www.jsonrpc.org/specification) messages. 
    - `SqsChannel` added - Reads messages from an SQS queue.
    - Added exposed method `sendToQueue(String queueProducerName, String message)` that sends a message to a queue. 
    - Added `AtExpose.addQueueProducer(String queueProducerName, IQueueProducer queueProducer)` that adds queue producers to a collection.

## 0.9.25
_2017-06-23_
- Removed proprietary JsonOrdered. 
- Better error messages from exposed code including class, method and line number. 
- Logger encryption replaced proprietary with cipher from basic-utils.

## 0.9.24
- Uses the crypto from basic-utils instead

## 0.9.23
- Removed see-alsos annotation

## 0.9.22
- Can now expose package private methods

## 0.9.21
- More detailed error messages. 

## 0.9.20
- Refactoring. 

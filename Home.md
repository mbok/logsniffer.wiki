![](https://raw.githubusercontent.com/logsniffer/logsniffer/master/logo-109x150.png)

# Introduction
logsniffer is a open source web tool for viewing, monitoring and analyzing log data. Inspired by shell tools like `less`, `tail` and `grep` we built logsniffer with the vision to make logs accessible in a same way from a smart web interface.

# Key concepts
To understand how logsniffer works you should have a quick look on the key concepts and how these stick together.

# What is a log entry?
A log entry represents in logsniffer a single logged message in the continuous log stream. logsniffers parses the raw log message and structures it for further processing into the following information parts:
* The start and the end offset of the message in the raw log medium to allow navigation
* A map of `fields`: The fields (in Java a Map) arise from the original message in dependency of the log source / reader configuration. A field is identified by a string key and a value of arbitrary type. Due to the fields are serialized for further processing to JSON the following (Java) types are supported to guarantee correct deserialization: Byte, Boolean, String, Date, SeverityLevel, Integer, Long, Float, Double, List of values, Map of values or a complex object.
* In the `fields` map the below values are preserved:
  * Optional `_timestamp` value of type Date to represent the timestamp of the log message
  * Optional `_severity` value of type SeverityLevel to represent the level of the log message
  * The `_raw` value which contains the whole original message in string format 

## What is a log source?
A log source accesses the log data from it's physical medium like files, database etc. and transfers it to log entries, which will be displayed in the viewer, monitored and analysed.

A log source is defined and configured flexibly on logsniffer's web interface. The configuration addresses typically the below aspects:
* The physical representation of the log e.g. file, database etc. and how this can be accessed.
* A reader configuration for parsing the raw log data into the described log entries format.
* Several filters to be able to post-process the parsed fields. Example: Type conversion from string to date format for fields with date information.

## What is a sniffer?
A sniffer is a configuration entity in logsniffer used for monitoring of logs. It's defined and configured flexibly by the user on logsniffer's web interface.

A sniffer is either active or passive. Once activated the sniffer is scheduled continuously with the the defined interval and scans logs for entries of the specific interest. Example: Scan for entries with erroneous severity. 

Detected events are stored in the own Elasticsearch index for further retrieval and published optionally to configured publishers like e-mail, http targets etc.

## What is an event?
An event stays for one or multiple log entries recognised and recorded by a sniffer. It represents usually an occurrence of specified interest on the underlying system. An event is composed of following attributes:
* `entries`: List of log entries representing the event
* `fields`:  A map of fields with values extracted or calculated from the matching entries. Example: A grep scanner stores the matching groups in fields.

## What is a publisher?
A publisher is configured in context of a sniffer to push the recognized events to the specific channel like mail, http etc. Publishing of events happens additionally to the main use case of storing events in the own Elasticsearch index.
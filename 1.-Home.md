![](https://raw.githubusercontent.com/logsniffer/logsniffer/master/logo-109x150.png)

# Introduction
logsniffer is a open source web tool for viewing, monitoring and analysing log data. Inspired by shell tools like `less`, `tail` and `grep` we built logsniffer with the vision to make logs accessible in a same way from a smart web interface.

# Key concepts
To understand how logsniffer works you should have a quick look on the key concepts and how these stick together.

# What is a log entry?
A log entry represents in logsniffer a single logged message in the continuous log stream. logsniffers parses the raw log message and structurizes it for further processing into the following information parts:
* Optional _timestamp_
* Optional _severity_
* A set of arbitrary fields
* The _raw_ message
* The start and the end offset of the message in the raw log medium to allow navigation

## Log source
A log source transfers log data from it's physical medium like files, database etc. into a structured representation.

A log source is a persisted configuration entity which defines
* The physical representation of the log e.g. file, database etc. and how this can be accessed
* A reader configuration for parsing raw log data
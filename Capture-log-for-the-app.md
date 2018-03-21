The user application can set log level of the logging and save log to files using Spark SDK interface.

# Log level

There are following 7 levels for logging
```
public enum LogLevel {
    NO, ERROR, WARNING, INFO, DEBUG, VERBOSE, ALL
}
```

and the log level can be set with 
```
spark.setLogLevel(Spark.LogLevel.DEBUG)
```
# Log capture

Spark SDK offers a log capture utils to read from logcat

|Spark SDK|Log Capture|
|--------|:-----|
|LogLevel.NO|adb logcat *:S \| grep \<processId\>|
|LogLevel.ERROR|adb logcat *:E \| grep \<processId\>|
|LogLevel.WARN|adb logcat *:W \| grep \<processId\>|
|LogLevel.INFO|adb logcat SQ:W wels:W *:I \| grep \<processId\>|
|LogLevel.DEBUG|adb logcat SQ:W wels:W UTIL:W *:&#68; \| grep \<processId\>|
|LogLevel.VERBOSE|adb logcat *:V \| grep \<processId\>|
|LogLevel.ALL|adb logcat *:V|
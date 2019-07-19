For any program, logging a central requirement. Used for debugging and testing, especially when the program runs on a remote platform (like a robot...).

__FlashLib__ too finds logging an important functionality.

## SLF4J
__SLF4J__ is a popular logging facade for _Java_. It's logging interface `org.slf4j.Logger` is simple to use and quite intuitive. Please read about it further [here](https://www.slf4j.org/docs.html).

### Implementation
Because __SLF4J__ is a facade, it doesn't actually provide an implementation. __FlashLib__ uses a custom implementation based on the `java.util.logging.Logger`.

Implementation code is located in the `com.flash3388.flashlib.util.logging` package.

## Usage
Unlike standard use for __SLF4J__, __FlashLib__ prefers to regard loggers like any other class dependency, which means they are passed via the constructor of a class. You will notice that several classes in __FlashLib__ expects that.

### Creating a logger
Because of the change in logger usage, __FlashLib__ provides the `LoggerBuilder` class which allows configuring a logger and building it.

#### Builder Configurations

__**Name**__<br/>
Each logger has name, which can be used to identify it in the case of multiple loggers. The name is received in the constructor of `LoggerBuilder`.

Using the same name twice, will cause an exception. 

__**Level**__<br/>
The logger is has a minimal logging level which limits which logs are really handled. Log levels bellow the defined level will not be logged. Use `setLogLevel` to set. The default is `INFO`.

It is recommended that on production environments, `INFO` level is used. But for testing and debugging, either `DEBUG` or `TRACE`.

When developing, you may find it useful to add `DEBUG` or `TRACE` level logs into your program in advance, which will make debugging as simple as changing the logging level.

__**Console logging**__<br/>
Enables logging into `syserr`. Disabled by default. Can be configured using `enableConsoleLogging`.

This logging handler is largely useless for remote platforms, but might be useful for debugging, and test runs.

__**File logging**__<br/>
Enables logging into a file (or multiple files). 

##### Destination File
The destination file is defined by a pattern which matches the `java.util.logging.FileHandler` file name pattern. You may define the pattern using `setFilePattern`.

The destination file may also be defined with a parent. There is no default, and this can be defined using `setLogFilesParent`.

##### File Config
It is possible to configure size limitations for the log file. Use `setLogFileConfig` with the `LogFileConfig` class. This class allows defining the maximum size of a log file, which will force rotating to another log file, and also defining the max amount of log files.

If the log pattern doesn't support multiple files (see `java.util.logging.FileHandler` for more information), then the log file will be overridden. 

The files used will be rotated as writing continues, so files may be overridden.

##### Time-Date Patterns
You may define a pattern for the file which is based on the current time. Using `setTimeBasedFilePattern`.

You may define the log parent to a name based on the current date. Use `setDateBasedFilesParent`. This will set the parent to `logs/{logger name}/{current date}` under a given root.

##### Formatter
You may set a formatter (`java.util.logging.Formatter`) to format the output to the log file. Use `setFileLogFormatter`. 

__FlashLib__ provides `JsonFormatter` class and recommends using it.

##### Delegated Logging
Writing to files can be costly. Because of this, __FlashLib__ provides a delegated logging feature. In essence, instead of logging directly to the file, a call to the logger stores the log in a buffer, which is periodically flushed. 

Use `enabledDelegatedFileLogging` to enable this feature.
The buffer is a blocking queue, and is limited in size. You may modify the buffer size using `setDelegatedLoggingCapacity`.

When performance is important, it is recommended to use this feature.

#### Logging Factory
Alternatively, it is possible to use the `Logging` class to create a logger quickly. Instead of manually configuring the logger with `LoggerBuilder`, Use the `Logging` class for quick configurations.

They following configurations are available:
- `consoleLogger` - Uses default logger settings, with `enableConsoleLogging`.
- `fileLogger` - Uses default logger settings, adding to it file logging with the follwing configurations:
  - `setFileLogFormatter` with `JsonFormatter` for file formatting
  - `setDateBasedFilesParent` - for date based parent
  - `setTimeBasedFilePattern` - for time based file pattern
- `stub` - a stub logger, does nothing

### Robot Logger
A robot is defined to have a single logger, which is passed to `RobotMain.start`. This logger is available via the robot dependencies: `RunningRobot.INSTANCE.get().getLogger()`. Some __FlashLib__ classes, which require a logger, contain a constructor overload which accesses the robot dependencies to retrieve the logger. This is largely intended to ease creation of instances.
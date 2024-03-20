# Usage

In this section you will learn how to use `loggingpython` in your project.

## Simple example

First, import the package and create a logger:
```python
import loggingpython as lp

# Create a simple logger with a file handler and a console handler
logger = lp.getBasicLogger()
```

``` python
# Create a logger
logger = lp.getLogger()

# Add a FileHandler
filehandler = lp.FileHandler(logger.name)
logger.addHandler(filehandler)

# Add a ConsoleHandler
consolehandler = lp.ConsoleHandler()
logger.addHandler(consolehandler)

# Creat a JSONhandler
jsonhandler = lp.JSONHandler()
logger.addHandler(jsonhandler)

# Creat a SQLHandler
sqlhandler = lp.SQLHandler()
logger.addHandler(sqlhandler)

# Creat a CSVHandler
csvhandler = lp.CSVHandler(logger.name)
logger.addHandler(csvhandler)
```

Now you can use the logger to generate different types of log messages:

``` python
# Log messages at different levels
logger.debug("This is a debug message.")
logger.info("This is an info message.")
logger.warning("This is a warning.")
logger.error("This is an error.")
logger.critical("This is a critical error.")
```

## Further examples

Further examples and instructions for using `loggingpython` can be found in the [API reference](api_reference.md).
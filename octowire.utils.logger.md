[Return to main page](./)

# octowire.utils.Logger tools

Octowire's Logger tools. Printing helper.

    class octowire.utils.Logger.Logger
        Bases: object

**Table of Contents**

- [Constants](#constants)
- [handle](#handletext-level0)
- [print_tabulate](#print_tabulatedata-headers)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
DEFAULT = 0
ERROR = 1
HEADER = 6
INFO = 3
RESULT = 4
SUCCESS = 2
USER_INTERACT = 5
WARNING = 7
```


-----------------------------
## handle(text, level=0)

This function prints a given string in different colors.

*text*: the string to print on the console.
*level*: the message category.

**Return**: Nothing.


-----------------------------
## print_tabulate(data, headers)

Print data in a beautiful tab.

*data*: List of lists.
*headers*: Headers for the data list.

**Return**: Nothing.


-----------------------------
## Example

```python
from octowire.utils.Logger import Logger

# Instantiate Logger Class
my_logger = Logger()

# Print Success message
my_logger.handle("It is a success!", my_logger.SUCCESS)

# Print Result message
my_logger.handle(f"Your result: {result}.", my_logger.RESULT)

# Print User interaction needed message
my_logger.handle("Please press Octowire's User button...", my_logger.USER_INTERACT)

# Print message without formatting
my_logger.handle("Simple printing.", my_logger.DEFAULT)
# OR
my_logger.handle("Simple printing.")

# Print INFO message
my_logger.handle("INFO", my_logger.INFO)

# Print Header message
my_logger.handle("Header.", my_logger.HEADER)

# Print Warning message
my_logger.handle("This is a warning.", my_logger.WARNING)

# Print a table
my_logger.print_tabulate(data=[{"Firstname": "John", "Lastname": "Doe"}, {"Firstname": "Jane", "Lastname": "Doe"}], headers=headers={"Firstname": "Firstname", "Lastname": "Lastname"})
```

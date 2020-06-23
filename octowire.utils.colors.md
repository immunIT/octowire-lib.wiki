[Return to main page](./)

# octowire.utils.Colors tools

Octowire's Colors tool class. Useful for printing.

     class octowire.utils.Colors.Colors

**Table of Contents**

- [Constants](#constants)
- [Example](#example)


-----------------------------
## Constants

Default constants available when using the library.

```python
Bases: object
BOLD = '\x1b[1m'
ENDC = '\x1b[0m'
FAIL = '\x1b[91m'
HEADER = '\x1b[95m'
OKBLUE = '\x1b[94m'
OKGREEN = '\x1b[92m'
UNDERLINE = '\x1b[4m'
WARNING = '\x1b[93m'
```


-----------------------------
## Example

```python
from octowire.utils.Colors import Colors

# Print in BOLD
print(f"{Colors.BOLD}Bold text{Colors.ENDC}"

# Print in blue
print(f"{Colors.Blue}Blue text{Colors.ENDC}"
```

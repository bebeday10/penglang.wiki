`say()` is a command in [PengLang](PengLang). It let's the program say something.

# Parameters

- message: The message to say back.

# Source

```python
from rich import print

def say(message):
    """
    This is a task that makes penguins say stuff

    Args:
        message (Any): the message to say, can be any type, it will be converted to a string before being printed
    """
    print(message)
```
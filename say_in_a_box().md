`say_in_a_box()` let's the program say stuff in a box.

# Parameters
- message (Any): the message to say
- title (Any): the title of the box
- box_color (str): the color of the box

# Source
```python
from rich.panel import Panel

def say_in_a_box(message, title, box_color):
    """
    say stuff, but in a box

    Args:
        message (Any): the message to say
        title (Any): the title of the box
        box_color (str): the color of the box
    """

    print(
        Panel(
           renderable=message,
           title=title,
           border_style=box_color

        )
    )
```
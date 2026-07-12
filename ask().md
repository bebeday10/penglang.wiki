`ask()` is a command in [PengLang](PengLang). It let's the user type something, and the program gets it back.

You can add a parameter called `question`, and it will add that to part of the question.

# Source

```python
def penguin_ask(question) -> str:
    """
    asks the user and gives it to you

    Args:
        question (str): your question

    Returns:
        str: their answer
    """
    return input(question)
```
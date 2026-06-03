**Function Factory** is a _factory_ in [PengLang](PengLang). [Penguins](Penguin) can drive around the factory without restrictions, because it's free for everyone. It is one of the most important factories at [Penguin City](<Penguin City>), because it is one of the main reasons of the economy being stable.

# Etymology 
Function is a task like `say()`. Factory is a place that produces stuff.

# Making functions using the Function Factory

The factory is **always** on hold.  
In PengLang, the factory is called using `penguin_function_maker`.  
For example:
```python
say_hello = penguin_function_maker(typeofthing="say", message="hello")
```
Here is the process of what they were doing:
```ASCII
🐧->🏭
inside 🏭: 🐧 ⚒️ 📃(type: "say", message: "hello")
🐧 give variable say_hello 📃(type: "say", message: "hello")
```
You can now call the variable.
```python
say_hello()
```
```ASCII
🏭: start func: say_hello(), do: say("hello")
```
```python
hello
```
# Running Functions
A factory-made function is ran by going to the factory and asking: "May I be ran?", and then the factory runs the function. The factory remembers functions once they are made.

# The current state of the factory
Currently, the factory can't work by itself. It has to ask penguins to do the job for them. Please don't pressure the factory.
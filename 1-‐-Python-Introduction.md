# What is programming?

Imagine you want to tell a story to someone who speaks a different language - you'd need to learn their language first, right? Programming is very similar! It's like learning a special language that lets you talk to computers and tell them what to do.

When you program, you're basically writing a set of instructions (called "code") that tells the computer how to perform specific tasks. Think of it like writing a recipe:

- When you write a recipe, you list steps like "mix flour and sugar" or "bake for 30 minutes"
- When you write code, you give instructions like "display this message" or "add these numbers"

# How computer understand code

Computers don't actually understand human languages or even programming languages directly! They only understand two numbers: 0 and 1. This is called binary code. So how does it work? Let's break it down:

1. You write code in a programming language (like Python or JavaScript)
2. A special program called a compiler or interpreter translates your code into binary (those 0s and 1s)
3. The computer reads these 0s and 1s and performs the actions you wanted

# Basic concept of algorithms

An algorithm is simply a step-by-step set of instructions to solve a problem or complete a task. You actually use algorithms in your daily life without realizing it!

Here's a real-life example of an algorithm:
Making a sandwich:

1. Get two slices of bread
2. Spread butter on one side of each slice
3. Add your favorite toppings
4. Put the slices together
5. Cut the sandwich (optional)

In programming, algorithms work the same way - they're just more specific and written in code. Whether you're sorting a list of numbers, searching for a name in a database, or calculating the fastest route on a map, you're using algorithms.

Think of an algorithm as your planning process before writing actual code - it's like sketching out your solution on paper before building something.

# Python? What is Python

Python is one of many popular programming language, created by Guido Van Rossum in 1991. Python can be used for many things, not limited to:
- Web development
- Software development
- Complex mathematics
- System scripting
- Machine Learning
- etc.

## Why use python

- Python works on many different platforms (Operating Systems); Windows, Mac, Linux, Raspberry Pi, etc
- Python has a simple syntax similar to English language
- Python has syntax that allows devs to write programs with fewer lines than other languages
- Python runs on an interpreter system, meaning that code can be executed as sson as it is written. This means that prototyping can be very quick
- Python can be treated in a procedural way, an object-oriented war, or a functional way

## Good to knows

The most recent major version of Python is Python 3, in which this tutorial will be based on. Python 2, although not being updated with anything other than security updates, is still quite popular

## Python Syntax compared to other programming languages

- Python was designed for readability, and has some similarities to the English language with influence from mathematics.
- Python uses new lines to complete a command, as opposed to other programming languages which often use semicolons or parentheses.
- Python relies on indentation, using whitespace, to define scope; such as the scope of loops, functions and classes. Other programming languages often use curly-brackets for this purpose.

## How to run python code

Python being an interpreted language, can be ran through both scripting and interactive shell mode.

### Running python from shell

Running python on an interactive shell means that code can be executed as soon as it is written. Here are the steps to launch a python shell:

1. (Windows) Press `Windows + R` on your keyboard and type `cmd` to open window's command line shell

2. In the terminal type:
```bash
# Open terminal/command prompt and type:
python

# Or on some systems:
python3
```

3. Using the shell (example)
```bash
# printing hello world!
>>> print("Hello, World!")
Hello, World!

# doing additions
>>> 2 + 2
4

# priting variable
>>> name = "Python"
>>> print(f"I love {name}")
I love Python
```

### Running python as a script

This is the most common way of running python program because this way the script is easier to edit and debug when you encounter some errors!

1. Create a file called `hello.py`

> All python scripts have `.py` exntension

2. Write these lines of code

```python
print("Hello from script!")
```

3. Run the code using

```bash
python hello.py
```

It should print out `Hello from script!`
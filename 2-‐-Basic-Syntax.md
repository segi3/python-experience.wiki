# Python basic syntax

# Indentation

Indentation refers to the spaces at the beginning of a code line. Where in other programming laguages the indentation in code is for readibility only, the indentation in Python is very important!

> Python uses indentation to indicate a block of code

Example of indentation

```python
# Example of correct indentation
if 5 > 2:
    print('Five is greated than two!')
```

```python
# Python will give you an error if you skip the indentation
if 5 > 2:
print('Five is greated than two!')
```

The number of spaces is up to each person as a programmer, the most common use is four spaces (1 tab), but it has to be at least one

You have to use the same number of spaces in the same block of code, otherwise Python will give you and error

```python
# example of different number of spaces in the same block of code, this will give an error!
if 5 > 2:
    print("Five is greater than two!")
        print("Five is greater than two!")
```

# Variables

Variables are used to store information to be referenced and manipulated in a source code. They also provide a way of labeling data with a descriptive name, so our pgorams can be understoond more clearly by the reader and ourselves.

It is helpful to think of variables as containers that hold information. Their sole purpose is to label and store data in memory.

In python, variables are created when you assign a value to it:

```python
x = 5
name = "putri"
```

Python has no command for declaring a variable, we will learn more about vars in the next chapter!

# Comments

Comments in programming is a human-readable explanation or annotation in the source code. They are added with the purpose of making the source code easier for developers to understand, and are generally ignored by compilers and interpreters.

> Comment lines are ignored by compilers and interpreters, meaning comment lines are not going to be executed as an instruction

Python has commenting capability for the purpose of in-code documentation.

Here are ways you can utilize comments:
- Comments can be used to explain code
- Comments can be used to make code more readable
- Comments can be used to prevent execution when testing code

Comments starts with a `#` symbol, and python will render the rest of the line as comment

```python
# this is a comment! the statement below will print out "Hello, World!"
print("Hello, World!")
```

Comments can be placed at the end of line

```python
print("Hello, World!") # This is a comment also!
```

Comment doesn't have to be text that explains the code, it can be also used to prevent python from executing the code

```python
#print("Hello, World!")
print("Cheers, Mate!")
```
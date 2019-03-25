# Week 2 Notes

Welcome to Comp101 - The best first-year subject around! I'm your tutor, Luke, and you can contact me on the following email address:

lhedt@hotmail.com

## This Week

- About the Subject
- Commenting and Documentation
- Types
- Literals
- Variables
- Strings
- Conditionals/Flow Control
- Code Blocks and Indentation
- Maths Precedence

## About the Subject

Comp10001 is primarily a "how to write Python" subject, more than it is a strict CS subject. A lot of the content in lectures, especially guest lectures, however, will touch on the more exciting CS concepts like graphing, data manipulation and analytics, security, AI, machine learning possibly, and the internet.

Unfortunately, being a pythonic subject, a good amount of the assessment is about Python and all its weird design decisions, which means you should try and do as much coding in Python as you can so you discover and notate it's idiosyncrasies.

A lot of people will tell you this subject is difficult. It can be, if you make it so. The easiest ways to make it not difficult is to stay ahead of expectations in terms of grok sheets, and do extra coding practice. An hour a week on [Project Euler Problems](https://projecteuler.net/) is definitely enough. If not, we can look at making more complicated programs to do stuff.

### Assessment

This subject has 3 "Projects" in Grok, a Midsem Test, an End-Of-Sem Exam, and 12 Grok worksheets attached.

Grok sheets are the bulk of the learning exercises in this subject, most of them aren't overly hard, but they do take some thinking out. Don't do them the Sunday that they're due, that's too stressful. Try and stay ahead, that way when you inevitably feel burnt out at some point, you won't feel bad missing a week. Also it means we can talk about more fun things in tutes :D 
I have to stress, though: DO YOUR GROK SHEETS ALONE.

Projects can be stressful, so start them as soon as you get them. The more hours your brain has seen a problem, the more likely you'll find a neat solution in time.

The test and exam are hand-written, we can go through the example ones if you'd like. I don't have copies of anything you don't though, so it's within your best interest to do them before we go through them together.

### Outside of COMP10001

There are good reasons to take the subject other than just because you have to. Programming is fast becoming the most-sought-after skill in almost every field. It teaches you how computers think, why some errors just happen, and more generally, how to abstract a problem into its simplest form.

Also, Python is a great language to learn to automate simple, and even complex tasks, especially data analysis. It's really easy to write mock-ups in Python, so it's quite popular in-industry. Also when you do code exams for companies, it's a lot quicker to use python than anything else, all the tools you need for most tasks are in the standard Python library.

## Comments/Documentation

As mentioned multiple times, comments are ***Essential*** to writing good code. When working on real-life projects, quite often you'll find that knowing why you-from-the-past wrote a certain code block, or what some codeblocks do, will mean a days work.

For most humans, it's impossible to remember every part of a project, especially long ones, and ones you haven't touched in a while. So, to prevent pain, repeat this mantra:

**Write documentation like the person who's reading your code is very angry, somewhat murderous, and knows where you live.**

A lot of different dev houses have different commenting styles and guides. 
This is my basic guide, an alternate guide is available Here: https://realpython.com/documenting-python-code/#docstrings-background

Use Docstrings for long comments and proper function documentation. Use # Comments for short one-liners. 

### Script Header

This goes at the top of every script file.

```python
"""*****************************************************
* Author:
* StudentID:
* Date:
* Script Name:
* Purpose:		A couple of lines is appropriate here,
*				Including how to run the script
********************************************************
"""
```

### Function Header

This goes under the definition of every function

```python
def function(Param1, Param2):
    """*****
    * What does the function do?
    * --------
    * Parameters:
    *	- Param 1: Type - What is it?
    *	- Param 2: Type - What is it?
    * --------
    * Return:
    *	- Type: What is it?
    """
    
    # Code Here
```

### Code Block

This can go above most `if, for, while` blocks.

```python
# Very brief desciption of what the block is doing.
# Probably only needed if it's not immediately obvious
for i in range(0,10):
    print("*" * i)
```

### Any other confusing code lines or hacks

`# What does it do? Why?`

### Documentation

In a line: What does each thing do and how do I use it? Doesn't have to be in-code, external documentation is also important.

## Types

Python is what's known as a "weakly-typed" language, which in practical terms, means Python does all the work in deciding what "type" a given variable is, and thus, how to store it in memory. Other languages in this class include JavaScript and Haskell.

This is opposed to "strongly-typed" languages like C, C#, Java, and TypeScript, where you have to explicitly tell the language what type each variable is, and it then converts the contents to binary and stores it in memory. The variable doesn't mutate types from there, but most languages have a way of converting between types for different purposes.

The main "types" of data that Python will store are as follows:

| Type   | What is it                                                   |
| ------ | ------------------------------------------------------------ |
| int    | Integers, ie Whole Numbers                                   |
| float  | Floating Point Numbers, ie decimals                          |
| string | A list of characters, often ASCII (like your keyboard letters) |
| bool   | A simple variable holding `True` or `False`.                 |



## Literals

Literals generally just refer to hard-coded values within a script. For example:

```python
def C2F(degC):
    far = (9 * degC)/5 + 32
    return far

print("100 Degrees Celcius in Farenheit is: " + C2F(100))
```

In the above script, 9, 5, 32, 100, and the string `"100 Degrees Celcius in Farenheit is: "` would be literals, because they're hard-coded, and `far` is a variable, because its value can change.

I guess the correct distinction would be: `variables` "hold" a value, whereas `literals` "are" values. No need to get into the philosophy of that one though.

## Variables

Not a lot to say on variables. As mentioned, they hold variables, which usually have a type (don't we all? :p ). Python assigns that type instead of you.

Python is what's called an "interpreted" language, which means it reads the script line-by-line from top-to-bottom, for the most part, and translates the program into machine code at the end of each line. This makes it interactive, but it means you can't reference (or check) something before you've given it a value, python will complain.

Variables can be reassigned, they're not constant. Some variable control:

 ```python
# Assigning a variable
name = "Luke"
age = 21
weight = 70.0
email = "lhedt@hotmail.com"
job = "Apps Developer/Tutor"

# Reassign a variable
weight = 75.0
# Did I go to the gym, or eat a cake? Who knows.

# Infix number manipulation
age += 1		# Adds 1 to age for the rest of the script
weight -= 5		# Takes 5 from weight
age *= 2		# My age in another lifetime, doubles it.
weight /= 3		# Divides my weight by 3 (Order matters here, so be careful!)
 ```

## Strings

In a lot of languages, strings can be a real pain to deal with. Especially C. Python understands this, so it has a lot of simple controls to use with strings. The main basic features:

- Concatenation

  `"String 1" + "String 2"` outputs: `"String 1String 2"`

- Formatting

  ```python
  var = 7
  "There are {0} days in a week".format(var)
  # ---- Output:
  > There are 7 days in a week
  ```

- Slicing

  `"PeterPiperPickedAPeckOfPickledPeppers"[0:5]` outputs: `"Peter"`

- Reverse-Indexing

  `"Backwards"[-1]` outputs `'s'`

More Here: https://www.programiz.com/python-programming/methods/string

## Conditionals/Flow Control

Flow Control is how we distinguish a simple instruction script from a basic program - the ability to make decisions based on program or variable *state*.

We use `"if, elif, else"` blocks in python to determine which code segments to run.

For example:

```python
mock_data = 10

if mock_data < 10:
    print("Data is less than 10!")
elif mock_data > 10:
    print("Data is greater than 10!")
else:
    print("Data is 10!")
```

Most conditionals require some kind of comparison, so Python has a few tools for making them:

| Comparator | Function                 |
| ---------- | ------------------------ |
| ==         | Equals                   |
| !=         | NOT Equals               |
| >          | Greater than             |
| <          | Less than                |
| >=         | Greater than OR Equal to |
| <=         | Less than OR equal to    |

Evidently, these comparators form the basis of logical statements (or conditionals) in Python.
Technically speaking, these are all known as "infix functions", they take 2 arguments but they go between them.

This is opposed to "prefix functions" like `sorted()` or `print()` which go before the arguments (and generally use params).

`!(<condition>)` is a function you might find helpful, it negates the condition inside the brackets.

## Code Blocks and Indentation

Code blocks are series of instructions that are logically run together, they can be one line or 100 (in theory). In most C-like languages, code blocks are determined by braces: `{` and `}`. 

Python isn't a C-like language, it's its own beast. The creators of the language decided to make indentation the primary method of determining code block start and end. This decision was essentially to force people to write neat code that is easy to read. IN THEORY. Unsurprising to anyone, there's plenty of shite-looking Python code on the internet, despite Python.org's best intentions.

```python
greeting = "Hi There!"
greeting_night = "Good Evening!"
time_now = time.now() 	# This one comes from a library

# No one said my examples had to be good right?
if time_now > time.noon:
    # Everything at this indentation level or greater is in the same block
    print(greeting_night)
    time_now = time.morning
    # The block ends here because the next line is at a lower indentation level
else:
    print(greeting)
```

Python Standard, which Tim will enforce viciously, because this subject is content-dry, requires that each indent level be specified by 4 space characters. No more. No less. Four shalt be the number thou shalt count, and the number of the counting shall be four. Five shalt thou not count, nor either count thou three, excepting that thou then proceed to four. Six is right out. Once the number four, being the fourth number, be reached, then, writest thou thy Holy Code Grenade of Antioch towards thine interpreter, who, being error-free in My sight, shall execute it.

## Maths Precedence

Taken from: https://www.programiz.com/python-programming/precedence-associativity#precedence

Knowing this order isn't essential to the subject, and some of these ops you won't use this year (Unary, Bitwise ops), but it might be handy to know these. Anything on the same level is considered "associative," meaning it is evaluated (typically) from left-to-right.

| Operators                                    | Meaning                                           |
| :------------------------------------------- | :------------------------------------------------ |
| ()                                           | Parentheses                                       |
| **                                           | Exponent                                          |
| +x, -x, ~x                                   | Unary plus, Unary minus, Bitwise NOT              |
| *, /, //, %                                  | Multiplication, Division, Floor division, Modulus |
| +, -                                         | Addition, Subtraction                             |
| <<, >>                                       | Bitwise shift operators                           |
| &                                            | Bitwise AND                                       |
| ^                                            | Bitwise XOR                                       |
| \|                                           | Bitwise OR                                        |
| ==, !=, >, >=, <, <=, is, is not, in, not in | Comparisions, Identity, Membership operators      |
| not                                          | Logical NOT                                       |
| and                                          | Logical AND                                       |
| or                                           | Logical OR                                        |




# Week 2 Notes

Welcome to Comp101 - The best first-year subject around! I'm your tutor, Luke, and you can contact me on the following email address:

lhedt@hotmail.com

## This Week

- About the Subject

- Types

- Literals

- Variables

- Strings

- Conditionals/Flow Control

- Comments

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

More Here: https://www.programiz.com/python-programming/methods/string

## Conditionals/Flow Control

## Comments
# Week 3 Handout
## This Week

- Functions

- Methods

- Objects and Classes

  ##  Functions

Functions are essentially just blocks of code that can be called elsewhere in your script or program. The can be somewhat related to mathematical functions, but not by necessity.

Functions take some input, manipulate the input, and then give some output (typically).

A typical python function would look something like this:

```python
def cel2far(degCel):
    """*****
    * Don't forget a comment!
    * Converts a celcius temperature to its farenheit equivalent
    * ------
    * Inputs:
    *	- degCel: float - the temp in celcius.
    * Returns:
    *	- float: the temp in farenheit
    """
    return (degCel * (9.0/5) + 32)
```

Or it might be more complicated. You can even call functions inside functions. Here's a function that works out if the date given is valid or not.

```python
def isValidDate(dd, mm, yy):
    """Checks if the given AD date is valid.
    * Doesn't look at BC dates, and assumes positive years are
    * in the Gregorian Calendar.
    * Based On: https://www.includehelp.com/c-programs/validate-date.aspx
    * ------
    * Inputs:
    *	- dd: int - the day
    *	- mm: int - the month
    *	- yy: int - the year
    * Returns:
    *	- bool: True if the date is a non-negative Gregorian valid date.
    """
    
    # Don't forget "Range" doesn't look at the final value.
    
    # check year
    if !((yy >= 0) and (yy <= 9999)):
        return False
    
    # check month
    if !(mm in range(1,13)):
        return False
    
    # Check Feb
    if mm == 2:
        if (dd in range(1,29)):
            return True
        # Check weird year rules
        elif (yy % 400 == 0 or (yy % 4 == 0 and yy % 100 != 0)) and dd in range(1,30):
            return True
        else:
            return False
    
    # Check Short Months
    if (mm in [4,6,9,11]):
        if dd in range(1,31):
            return True
        
    # Check Long Months
    else:
        if dd in range(1,32):
            return True
        
    # If somehow you get here, it can't be a valid date
    return False

    
```

The above function is not well written, the logic isn't super clear, it doesn't flow well. Your homework is to clean it up.



## Methods

Methods are just functions that are attached to a data type (or class or object). Both methods and functions can mutate data, though many return a new copy, not changing the original.

Methods are called with a dot operator like so:

```python
purpose = "What is an Oryx for? Making more Oryxs"
print(purpose.upper())
> 'WHAT IS AN ORYX FOR? MAKING MORE ORYXS'

```

## Classes

A preface: You WILL NOT need to write, read or understand classes in this subject. They won't come up again until you do Object Oriented Software Development. Don't feel scared if this segment doesn't make sense.

So if methods and functions are the same, but are just called differently, why do we have both in Python?

Great question! Essentially, once again, we have to look at what Python is and why it exists. Back in the 90s... wait, you guys aren't 90s kids. Yikes I feel old.

Anyway, back in the 90s, there wasn't a huge amount of really good high-level languages (meaning, languages that do a lot of the work of memory management and data structuring for you). A lot of the languages they used back then are only talked about by people who still use vim as a primary editor. Anyway, Guido Van Rossum came along and decided to invent a language that put readability and ease of development as key focus points, and made it open source, and basically everyone thought it wasn't too bad.

But the above goals don't really preference any particular design philosophy as far as how things should work, and Guido never really enforced a rigid style. In fact, python has its own "pythonic" style, which is similarly confusing and you shouldn't worry about it. Anyway, unlike C and Java and GoLang and GHC which had lead designers who shaped how the language should work, Python didn't really, and it evolved naturally. Then it got big and then canned in favour of Python 2, which also got big and replaced by Python 3. Python 3 is actually really good, but its design philosophy is a little bit of "don't let Py2 mistakes happen again".

Anyway, Python sort of contains a subsection of "I really like this one feature from x language," which means it does a bit of Procedural programming (what we're doing), a bit of Functional Programming (Third Year stuff), and a bit of Object Oriented programming (the current Industry Standard).

Because it has OO, Python has classes. Classes are conceptually a bit weird if you don't understand why we might want objects in our code, but suffice it to say, classes are just a set of variables and methods, which come together to form a type. They represent "an object of the type `<class name>`". They're not scary, they just don't make much sense if you don't understand why they're necessary, and none of the projects you do in this subject are big enough to need them.

But yeah, we have functions in python because functions do stuff and create output, and we have methods because python is also OO, and methods are part of OO.
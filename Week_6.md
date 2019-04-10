# Week 6

There's not a lot of content this week to talk about, so in summary:

## Write Neat, Readable code.

PEP8 is good for Python. Other languages have different layout philosophies. 

Generally if you take PEP8 to other languages, people will be happy.

## Document it well, so you in 2 weeks can see what you've done and why.

You're going to be smarter in 2 weeks, 1 month, 6 months from now. But you're also going to forget what you've written and how it works. Make it easy to see, then when you go to share your code, it won't be too painful.

## Debugging: You'll need to do it.

3 main methods: Print statements scattered everywhere. PythonTutor. Both are good but as your code gets more complex, pythontutor will struggle. 

Alternatively you can use `pdb` - The Python Debugger. It lets you set "break points" and see what values are, or step through each line individually.

Put `import pdb` at the top of your file, and `pdb.set_trace()` where you want the code to stop executing.

**Commands**:

| Command | What it does                                   |
| ------- | ---------------------------------------------- |
| n       | Execute next line                              |
| c       | complete execution                             |
| l       | list 3 lines before and after the current line |
| s       | step into a function call                      |
| b [int] | set a breakpoint at line number (eg b10)       |
| p       | print values                                   |

## Advanced: I have no idea what these are on. Hashing maybe?

We can talk about algorithms or something idk.

That's it really.



## So what the hell will we do in this tute?

Let's skip to next week and talk about modules, files and io.

### Modules

Basically they're python scripts that someone else wrote very kindly for us to use. Or, potentially, we wrote them, and are using them to keep unrelated code separate.

#### How do we use them?

3 ways:

```python
# 1. Import just the gcd and isinf function
from math import gcd, isinf
# Usage:
print(gcd(10,5))


# 2. Import the entire math library 
# (this is poor practice, I'll explain why below)
from math import *
# Usage:
print(remainder(10,3))

# 3. Have a logical reference to the library in your code.
# AKA the best way
import math
# Usage:
print(math.sqrt(102))
```

Why is 2 poor? **Because it increases your project size, and allows possible naming conflicts, ie 2 modules have the same function name.**

Why is 3 the best? **We can clearly see what library the function is from - so we can predict its behaviour.**

#### Writing our own modules

We can theoretically write out own modules! This is useful in codebases that do lots of different stuff.

> `~/usr/lhedt/Documents/fibo.py`
>
> ```python
> def print_fib(n):
>     """
>     Prints the Fibonacci sequence up to the value of n.
>     ------
>     Params:
>     	n - the largest fib number to print
>     """
>     a, b = 0, 1
>     while a < n:
>         print(a, end=' ')
>         a, b = b, a + b
>     print("")
>     
> def fib_list(n):
>     """
>     Returns a list of the Fibonacci sequence up to the value of n.
>     ------
>     Params:
>     	n - the largest fib number to print
>     ------
>     Returns:
>     	A list of the fib numbers up to the value of n.
>     """
>     a, b = 0, 1
>     result = []
>     while a < n:
>         result.append(a)
>         a, b = b, a + b
>     return result
> ```



> `~/usr/lhedt/Documents/main.py`
>
> ```python
> import fibo as fib
> 
> # Print a list of the fib numbers up to 100
> print(fib.fib_list(100))
> ```

Should you do the above in Grok? No, there's no need. Unless you're told to.

Should you do it in real life? Absolutely!

### Files and IO

So files are really just a collection of binary stuff on the disk, right? 

So what's a disk? 

**It's a storage device.**

Right, so what's a storage device?

**It's a place you put stuff so you can get at it later**

So it's like memory?

**Yeah, but memory is a lot quicker to access, and it disappears once the program closes**

Okay, but the way things are represented is the same in memory as on disk right?

**Not necessarily.**

Okay how would you describe it?

**Memory is like your cupboard. It can hold a bunch of stuff, stuff that you use every day, but it doesn't hold that much. Imagine if your cupboard could only fit the clothes you wear for one season. But also every time you leave the house, all your clothes disappear.**

**Now, a disk is like your storage unit halfway across town. It takes a while to get there, but it's huge! And everything in it can stay there theoretically forever.**

Mmmmkay, so how do I read files in python?

**You have to use the IO library (it's inbuilt into the python base)**

How does it work?

**Have an example, then we can talk**

```python
## This sample is from a Grok Worksheet - When you go to do it, DONT USE THIS

def concat_files(filename1, filename2, new_filename):
    """
    Prepends file 2 onto file 1, and writes it to a new file.
    ------
    Params:
    	filename1 - The name of the file to put second in the new file.
    	filename2 - The name of the file to put first in the new file.
    	new_filename - The name of the file to write to. (Will overwrite existing).
    """
    filestream1 = open(filename1, "r")
    filestream2 = open(filename2, "r")
    f1contents = filestream1.read()
    f2contents = filestream2.read()
    
    newFile = open(new_filename "w")
    newFile.write("%s%s" % (f2contents, f1contents))
    
    file1.close()
    file2.close()
    newFile.close()
```

This example is using an ancient technique that I wrote in 2016. Don't use the string formatting! fStrings are much nicer!

Anyway, what are we doing?

**open()** -> **It opens a file.**

What's with the second argument?

**That's the mode to open it in. The main modes are "Read, Write, Append, and + (Updating)"**

Okay, so what is a filestream?

**It's a bit out of scope, but essentially a filestream is the controller for the read-write head of a storage device. Python doesn't give you heaps of control, but in C and earlier languages (Before the later C standard) you basically programmed it yourself. It's interesting to note that the terminal, the keyboard and other IO devices also act as filestreams. More on that next sem.** 

So what does filestream.read() do?

**Reads the file into a string, stopping when it finds an EOF sentinel (also more on that next sem)**

Hmm okay. W TF is this though? `"%s%s" % (f2contents, f1contents)`

**That's a C-style string replacement. It's slower than f-strings, and is no longer taught. Don't use it this sem.**

Why do we have to close filestreams?

**When you open a filestream, generally it has a lock put on it. By closing it, we let other programs access the file again. Python will close the file if you forget, but it's poor practice to not close the file, especially if you have a forever-running program like a daemon or an OS. **

**Also, imagine if someone messaged you saying they were coming around sometime today (so you put on pants, gross), then they just never came, and didn't tell you they weren't anymore. How annoying!!**



## Challenge

We're going to write a module to play around with file path strings. It'll have the following functions.

```python
def get_upper_dir(path: string):
    """
    Removes the most right-ward directory level from the path.
    Works with file strings with both "/" and "\" style separators
    ------
    Inputs:
    	path : string - The path to get the directory from.
    ------
    Returns:
    	string - The path with the outer directory removed.
    Example Usage:
    	newPath = get_upper_dir("C:\Users\Luke\Documents\OBJs\simple.obj")
    	# newPath is "C:\Users\Luke\Documents\OBJs\"
    	newPath = get_upper_dir(newPath)
    	# newPath is now "C:\Users\Luke\Documents\"
    	newPath = get_upper_dir("https://www.google.com/maps")
    	# newPath is now "https://www.google.com/"
    	newPath = get_upper_dir(newPath)
    	# newPath is now "https://"
    	newPath = get_upper_dir(newPath)
    	# newPath is now "https:/"
    	newPath = get_upper_dir(newPath)
    	# newPath is now ""
    """
    
def get_file_name(path: string):
    """
    Returns the name and extension of the file from the path.
    A path with no file returns an empty string.
    Works with both "/" and "\" style separators
    But ignores files with no extension.
    ------
    Inputs:
    	path : string - The path to get the filename from.
    ------
    Returns:
    	string - The filename + extension. Empty if there's no file.
    Example Usage:
    	fileName = get_file_name("C:\Users\Luke\Documents\OBJs\simple.obj")
    	# fileName is "simple.obj"
    	fileName = get_file_name(fileName)
    	# fileName is "simple.obj"
    	fileName = get_file_name("C:\Users\Luke\Documents\OBJs\simple")
    	# fileName is ""
    """
    
def change_extension(path: string, newExt: string):
    """
    Returns the path with the new extension in place of the old.
    If the old path had no extension, append this one.
    ------
    Inputs:
    	path : string - The path to change the extension of.
    	newExt : string - The new extension to attach.
    ------
    Returns:
    	string - The filename + new extension.
    Example Usage:
    	filePath = change_extension("C:\Users\Luke\Documents\OBJs\simple.obj", ".mtl")
    	# filePath is "C:\Users\Luke\Documents\OBJs\simple.mtl"
    	filePath = change_extension(filePath, "")
    	# filePath is "C:\Users\Luke\Documents\OBJs\simple"
    	filePath = get_file_name(filePath, ".jpg")
    	# filePath is "C:\Users\Luke\Documents\OBJs\simple.jpg"
    """
```

I literally just wrote this in C# on Tuesday, so it's necessary and useful. And one day you might even use it in production code! (Python probably already does this in a library lol).
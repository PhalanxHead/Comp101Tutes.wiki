# Week 7 Handout

## Returning Early

The basic idea is that we minimise the number of compute cycles it takes to get some value from a function. This can be a double edged blade, and as always, good commenting will help either describe what is - or is supposed to be - happening.

Arbitrary Examples because I can:

```python
def letter_is_present_slow(needle: char, haystack: string):
    """
    Returns True if the letter is present in the given string.
    ------
    Input Params:
    	- needle: The letter to find
    	- haystack: The string to search in
    ------
    Returns:
    	bool
  	Note: This is a simplified version of an algorithmic problem called 
  	String Search that you will encounter in COMP10002.
    """
    present = False
    for letter in haystack:
        if letter == needle:
            present = True
            
    return Present

# VS: The quick boi
def letter_is_present_quick(needle: char, haystack: string):
    """
    Same as above but better
    """
    present = False
    for letter in haystack:
        if letter == needle:
            return Present
```

There are more relevant examples of returning early, but they're not as short, sweet, or on my brain. Sometimes it can mean skipping a large amount of comparisons, like imagine if the haystack in the above is 100 000 chars long! 

Keep in mind: You can have as many return statements as you need in a function! Once one is hit, the rest are ignored! Just keep it understandable!



## Default Arguments

Sometimes you want a function to just work in one way, unless you give it some other value. That's what Default Arguments do. (Also they make the argument optional, which can be handy).

Default Args have to be the last Parameters in the definition, but other than that, they're pretty handy.

Arbitrary example:

```python
def bubble_sort(uns_list, reverse=False):
    """
    Sorts an Unsorted List in-place from smallest-to-largest.
    Sorts largest-to-smallest if reversed is set to True.
    Returns the Sorted List.
    ------
    Input Params:
    	- uns_list: The list to Sort
    	- reverse (False): Will Reverse the sorted list order if True.
    	
    Note: O(n^2). Don't use in Real Life.
    """
    for passnum, val in enumerate(reversed(uns_list)):
        for i in range(passnum):
            # Need largest first in list if Reverse is True
            if reverse:
                if uns_list[i] < uns_list[i+1]:
                    swap_in_list(uns_list, i, i+1)
            else:
                if uns_list[i] > uns_list[i+1]:
                    swap_in_list(uns_list, i, i+1)
                    
    return uns_list
                
def swap_in_list(lst, indx1: int, indx2: int):
    """
    Swaps the values in the list at Index 1 and Index 2.
    This method doesn't use a temp variable. There's 0 reason to do this in the real 
    world, it saves 8 bytes of memory for like 2 CPU Cycles.
    ------
    Input Params:
    	- lst: The list to swap the values in
    	- indx1: The index of the first value to swap
    	- indx2: The index of the second value to swap
    ------
    Returns:
		lst with the swapped values
    """
    lst[indx1] = lst[indx1] + lst[indx2]
    lst[indx2] = lst[indx1] - lst[indx2]
    lst[indx1] = lst[indx1] - lst[indx2]
	
    return lst
```

So now you can use it like so:

```python
my_lst = [1,4,63,35,4,32,34,4,67,9,45,5]
print(bubble_sort(my_lst)) # Prints the list smallest->largest

my_lst = [1,4,63,35,4,32,34,4,67,9,45,5]
print(bubble_sort(my_lst, True)) # Prints the list largest->smallest

# This time we'll name the arguments because we can.
my_lst = [1,4,63,35,4,32,34,4,67,9,45,5]
print(bubble_sort(reverse=True, uns_list=my_lst)) # Prints the list largest->smallest
```

Note in the last call we've reversed the order of the arguments and named them. Once again, no reason we can't, and makes the code easier to read!



## The Call Stack

This will become more relevant when we discuss recursion BUT:

Computers need a way of deciding what order to execute code. As we've discussed, all Python function calls are just python functions that have been written elsewhere. So when you call a python function inside a loop, like `print()`, Python needs to stop what it's doing, run the code for `print()`, and then start again where it stopped.

This is done via the `call stack`. The Call Stack is your friend, and lets you know where your program (or someone else's module) broke, in particular, the line number, and why.

The Python call stack is generally fairly small for this subject, or even most python applications. If you use a language like C# or Java, the call stack can be hundreds of lines long! Haskell will even go out to tens of thousands of lines!

It's a joke sometimes to see a "Stack Overflow" error in programming, it's generally a problem with recursive functions that loop infinitely - the call stack gets full and never looks like shrinking, so the runtime complains.

## List Comprehensions

Now we're getting to the fun part of Python Programming (and starting with Python Idioms - the things that confuse non-python programmers) with Comprehensions.

Comprehensions are a primarily functional-programming concept to create "Collections" easily. They're generally one-liners for python that allow for generating, filtering or mapping values in lists, dictionaries or sets (ie, collections).

How does one write a comprehension? With practice.

The general formula:

`[final_value for value in source (optional condition)]`

Examples!

```python
## Generator Example (Simple)
lst = [i for i in range(0,100)]
# Is the same as:
lst = []
for i in range(0,100):
    lst.append(i)
    
## Generator Example (More Complex)
lst = [i + j for i in range(0,5) for j in range(0,3)]
# Is the same as:
lst = []
for i in range(0,5):
    for j in range(0,3):
        lst.append(i + j)
        
## Filter Example (Simple)
lst = [i for i in range(0,100) if not (i % 3)]
# Is the same as:
lst = []
for i in range(0,100):
    if (i % 3):
        # Do Nothing
    else:
        lst.append(i)
        
## Filter Example (More complex)
vowels = ['a','e','i','o','u']
haystack = "The Labour Theory of value states that the price of a commodity is equal to the sum of the value of the labour used to produce said commodity."

lst = [i for i in haystack if not i in vowels]
# Is the same as:
lst = []
for i in haystack:
    if not i in vowels:
        lst.append(i)
        
## Mapping Example (Simple)
vals = [i for i in range(0,50)]

lst = [i**3 for i in vals]
# Is the same as:
lst = []
for i in vals:
    lst.append(i**3)
    
## Mapping Example (More Complex)
phantom = "Turmoil has engulfed the Galactic Republic. The taxation of trade routes to outlying star systems is in dispute. Hoping to resolve the matter with a blockade of deadly battleships, the greedy Trade Federation has stopped all shipping to the small planet of Naboo. While the congress of the Republic endlessly debates this alarming chain of events, the Supreme Chancellor has secretly dispatched two Jedi Knights, the guardians of peace and justice in the galaxy, to settle the conflict...."

lst = [letter.upper() for letter in phantom]
# Is the same as:
lst = []
for letter in phantom:
    lst.append(letter.upper())
```

If it isn't already clear:
**Generating** - Creates a new list from some function and a loop.

**Filtering** - Creates a smaller list based on some condition and a loop or a function.

**Mapping** - Applies some function to all elements in a list.

You can combine all of these in funky ways with some practice. They're super powerful, and a cool way to create lists in a single line.

**Set Comprehensions** - The same but with Braces `{}` instead of Brackets `[]`. (For reference, these guys are Parentheses `()`, and these guys are Chevrons `<>`).

**Dictionary Comprehensions** - Similar, but you need to give it a key and a value instead of just a value.

`{value: key for key, value in d.items ()}`

I think you'd be unlucky to get a Dict Comprehension question on the exam, they're a little clunky, which is why we use DefaultDicts.
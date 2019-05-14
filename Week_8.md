# Week 8 Notes

This week:

- Exception Handling
- Iterators
- Itertools



Note: Technically I missed this week teaching, but here's all the notes.

## Exception Handling

Exceptions (or graceful failure) are a programming concept that involve handling generic errors in the middle of your code. For example, if you try to access beyond the end of a list, or try a bad typecast, Python will "throw" an Exception which you can then handle.

Exceptions are typically thrown in places that are  potentially dangerous to either your program or your computer (ie bad states). You might have notices that when an exception is thrown, your program typically crashes as well. Exception handling is designed to stop the crashing, and recover if possible.

**Note** 1: In Comp10001, you're not expected to write nor throw your own exceptions. That side will be covered more in SWEN20003 - Object Oriented Software Development. Python does have tools to let you write exceptions, but it involves using Classes which is obviously out of scope for the course.

**Note** 2: Exceptions should generally be used as a last resort, not the first line of data validation. Handling an exception is considered computationally expensive in comparison to a couple of if-statements, so if you can avoid exceptions, it doesn't hurt. That being said, don't intentionally avoid them when they're appropriate.

### Handling Exceptions:

Exceptions are handled using what's usually called a "try-except" structure. The code in the "try" section is, well, tried, and if the code fails, python looks for the relevant Exception to handle. Potentially there are none, which is fine, or there may be a generic one.

At the end of the block, it's possible you want to run some code section regardless of the "try" success, in which case you use a "finally" section. This might be some kind of clean-up or closing of connections to sockets/databases/other services.

An example:

```python
lst = [1,3,5,7,9]

try:
    x = int(input("Input a List Number: "))
    print(lst[x])
except ValueError as error:
    print("Don't be silly master! You can't turn dat into an int!")
    print(error)
except IndexError as error:
    print("Oopsie Woopsie! Sumwun made a hucky-wucky! You went too far in the wist!")
    print(error)
finally:
    print("This part happens regardless")
```

**Note**: You probably shouldn't use furry-voice as part of your exception handling. Some asshole somewhere decided that it's unprofessional or some shit idk.

### Assertions

Assertions act kind of like exceptions in that they will crash your program if they aren't satisfied.

Basically you give them some kind of boolean, and if the bool is false, the program crashes. 

```python
def withdraw ( amount , balance ):
	assert type (balance) == int
    
	if balance < -100:
		print ("Insufficient balance")
		return (balance)
	else :
		print ("Withdrawn")
		return (balance - amount)
```

Try to avoid using them gratuitously in Python if you can, they're also not a replacement for proper validation. They become more integral in C, when memory management is a task that developers have to undertake, and there is a good chance that the computer won't react the way you expect.

## CSV Files

CSV files are a fairly fundamental way to store tabulated data - each row of a CSV can be some kind of object, and each column is some kind of attribute.

eg: 

`emp.csv`

```csv
name,dob,phone,
Luke Hedt, 31-06-1980,+61 488 940
Sebastian Stan, 39-09-3958,+1 394 4950
```

represents:

| name           | dob        | phone           |
| -------------- | ---------- | --------------- |
| Luke Hedt      | 31-06-1980 | +61 488 555 940 |
| Sebastian Stan | 39-09-3958 | +1 394 888 4950 |

(No one said the data has to make sense)

The advantage of CSVs over say, Excel, is that they're written in plain-text, making them super easy to read for say, a Python program. The Python library includes the CSV module by default, you just have to import it. (For the record, there's a program called `pip` to manage python modules *not* in the standard library like Pandas, etc)

The Standard CSV reader reads the document into a list of some other objects, either dicts or other lists, where each line is that object. Here's some examples I shamelessly stole:

```python
import csv

# Saves the document as a List of Dictionaries
# Prints the entire contents of the Document but formatted worse

FNAME = 'emp.csv'
table = []
for line in csv.DictReader(open(FNAME)):
    table.append(line)
for row in table:
	print (row['name'], row['dob'], row['phone'])
```

```python
import csv

# Saves the document as a List of Lists
# Prints the Last PhoneNumber in the list

FNAME = 'emp.csv'
table = []
for line in csv.reader(open(FNAME)):
	table.append(line)
    
print(table[-1][2])
```

#### Why's it useful?

A bunch of data is formatted like this, or you can easily convert it into CSV format. Excel docs will usually format into CSV nicely. From there you can do anything with your data. 

Manual Entry is one of the slowest elements of any job. It's super boring and no one likes it. It's sooooo much easier to write a 100 line python script to enter the data from a CSV into a webpage than it is to copy and paste every field manually, no?

2 Real-World Examples: 

- One of my friends has spent the last 2 weeks entering Excel data into a webpage by hand.
- I wrote a python script to automatically create Formal Dinner Tables last year in the correct size. Before this, it was done by hand apparently. Ask Henry how he does it, he might have given up on my bad documentation. Have a go at writing one yourself - you now have all the skills you need.

## Iterators

Iterators are an object that has 2 elements - a current value and a next value. Technically they're singly-linked list nodes but that's out of scope. They can be created out of any "Iterable" collection - a list, a tuple, or even a dict!

Iterators cannot be traversed backwards - only forwards. Once you ask for the next value, everything you've seen so far will be "lost".

Note: An Iterator isn't a Python List itself, but an object created from a clone of one. Iterators created from lists don't destroy the original list. Technically you can't edit the iterator, but you can edit the original list!

### When are they used?

Why, in for loops! And manually but we really only care about for loops.

In fact, when you build a for loop, the exact execution cycle is this:

1. From the collection on the rhs, create an iterator, and give me the first element in the iterator. Assign it to the LHS variable.
2. Execute the code in the loop.
3. Get me the next item in the iterator, and assign it to the LHS variable.
4. If the next item isn't null, GOTO 2, else GOTO the end of the loop.

Pretty groovy huh? The main advantage here is memory saving. If you have a list of 100,000 elements, and you iterate through them, you don't have to store them all in Memory or Cache! You only need to know where the next element is, so the rest can be anywhere in short term storage or swap space! 

Yeah that sounded more exciting in the 90s.

More explicitly, you can also do this thing I stole:

```python
iterator = iter([1 ,2 ,3])

while True:
	try:
		print(next(iterator))
	except StopIteration:
		break
```

I've never done this in 5 years of programming. The only time I've seen it be relevant to me is in Unity's exception tracking. Still cool to know B) .



## Itertools

It's a python module!! Gives you a bunch of collection-relevant tools that are common but difficult to optimise well.

It's another toolset inspired by functional programming! Just like all the cool pythonic stuff!

They're handy tools! But also it's a big module so here's some highlights:

- cycle(): Will give you the next element in a sequence, or the first element if you hit the end of the sequence. Very handy.
- groupby(): Discretises a collection according to some condition or attribute.
- Combinatorics - n choose k, permutations, etc.
  - Yeah Methods was boring, so here's a way to not have to implement Methods functions again.

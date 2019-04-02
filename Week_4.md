# Week 4 Handout

## This Week

- What is CS and why do it?
- Iteration
- Tuples
- Lists
- Dictionaries

## What is CS and why do it?

Computer Science is a weird sounding term, right, it's not like "real science" like bio or chem or physics, or even psych, where you do experiments and record results and the teacher tells you your report needs more details and you've put your discussion inside your comments or whatever. Computer Science is all about data and algorithms, efficiency and interaction.

Computer Science is a really *really* broad field, with dozens of specialisations and areas to explore. In essence, the idea of Computer Science (at least in my opinion) is to make life easier for people, and yourself, and alleviate the suffering and inefficiency involved in paperwork. CS cuts into almost every other field too, and will continue to do so.

Medicine? Full of computers. Justin Zobel, one of the heads of Computing, was working on researching genomic processing. Also there's the obvious reduction in paperwork and bad handwriting, information delivery etc.

Farming? Full of computers. My tractor steers itself, there are automatic cow milkers that run on linux, you have to store records somehow.

Finance? (Financiers hate good programs, they all love excel. Feckin masochists if you ask me.)

Actually speaking of excel, most of the world's financial models currently sit inside a heap of spreadsheets somewhere inside the banks and the big four. What a crappy way to store data. It's so much work to get it into a decent looking graph!



We do CS because we want to make the world a better place using technology. Also because you can't escape technology, so you might as well learn to use it properly. And there isn't a company around who won't hire more good coders, so you're pretty set for a job if you want it.

## Iteration

So we can now write decide what our scripts should do based on a set of input factors, great. But the real power of computers is that they will happily sit there and do the same thing over and over again til the end of time. Or the end of your data structure. There are 2 ways to do iteration for Python. (As opposed to recursion, which is exactly the same but very different).

### Uncontrolled Iteration

A bit of a misnomer, but essentially, written as a `while` loop. `while` loops take a condition, and execute for as many times as the condition is `true`. Generally speaking, your condition shouldn't be "logically valid" (that is, some input should make your condition false so the loop doesn't run forever), however sometimes that is the desired behaviour. Your typical while loop looks like this:

```python
i = 10
while i > 0:
    print(i)
    i -= 1
```

The condition doesn't have to be numeric in nature, but it isn't uncommon.

Why's it called Uncontrolled Iteration? Well there's no end-state naturally built into the loop, it could be not-controlled, and therefore volatile if used without careful planning.

```python
# This runs forever
i = 2
while i > 0:
    print("HAHAHAHAHAHAHA")
```

Never forget to put your control inside the while loop. It's an easy mistake to make, and you'll kick yourself every time.

Ideally, you want every iteration to be like walking down a spiral staircase, ever closer to your destination. You don't want to get further away from the destination unless you really have to (or it's academically fun to, check out the Syracuse Problem).

### Controlled Iteration

Python also has a facility for "controlled iteration," that is, the loop itself has a natural end. It's called a `for` loop.

C-like languages let you run for-loops as integer-iterators by default, but Python isn't C-like, so you get this:

```python
for number in range(10): # Iterates through the numbers 0-9
    print(number)
```

The value for "number" changes for each iteration, generally. Once the code block (`print(number)` in this case) is finished, python changes the value for `number` to the next value in the "iterator (`range(10)`)" (don't worry, you don't have to remember term definitions), and runs the code block again with the new value of `number`.

I've never found a way to put a for-loop in an infinite loop yet, so they're generally safer than while-loops, though a little more restrictive, and sometimes cumbersome.

IMPORTANT: There's usually a way to write a for-loop as a while loop, and vice versa. Sometimes it's messier to do it once way. Always preference understandable code over complicated code, unless the performance increase is justified.

That being said, as a general rule, use a for-loop if you know how many iterations you're supposed to have, it minimises dumb mistakes, and is easier to understand at a glance.

### Recursion

Recursion is also a form of iteration, but is mostly out of scope for the subject. It will come up in Week 9, so I'll talk about it then. Suffice it to say, recursion does the same thing as iteration, in a completely different way. But be warned, here be dragons.

## Tuples

"Records," or tuples for anyone who does maths, are collections of other objects that are *immutable* - once created, they can't be changed. They can be written over though.

So what's the point? They're good for constants, and they're slightly more memory efficient than lists. They come up as coordinate systems in real life a lot.

Here's how you use them in python:

```python
myTuple = (0,0,0)
myTuple2 = ("Nice to meet you!", "This is my password")

print(myTuple)
> (0,0,0)
print(myTuple2[1])
> "This is my password"
```

They're indexable, both forward and in reverse, they're sliceable (I think), they're technically objects so they have methods associated with them. They're pretty much the same as lists, except once created, you can't add, change or remove elements unless you write over the tuple.

Their most common application is to return multiple variables from a function. This is one of Python's most useful features.

```python
# Oh yeah, you can specify types of arguments to python now.
# That feature is new since I did the subject
def applyMaths(startval: float, modval: float):
    return (startval + modval, startval - modval, starval * modval, startval / modval)
```



## Lists

"Lists" or linked lists for data structure nerds, are basically the same as tuples, but you can add, remove and change elements in them pretty easily without re-creating the entire thing.

You use them like this:

```python
myList = ["Here's a list", 5, 27.0, "Of Stuff"]
myList.append("This will go at the end")
myList.pop() # Removes the first element

myList[0] = 6

print(myList)
> [6, 27.9, "Of Stuff", "This will go at the end"]
```

Lists are probably the most common data structure you'll see around, python makes them really easy to use.

They have a boat-load of methods associated with them, and can be treated like other data structures if used correctly.

## Dictionaries

"Associative Arrays", AKA Dictionaries AKA HashMaps, directly associate 2 values. By this I mean, if we know the "key" value, we can instantly get out the "value" value. They're a "key-value pair" if you like. They're really handy, having a load of non-immediate uses, but their main advantage is they're super fast.

Here's how you might use them:

```python
myDict = {"key1":"value1", "key2":"value2"} 
print(myDict["key1"])
> value1
# Okay that's a bit generic

myUsefulDict = {"Username":"PhalanxHead", "FName":"Luke", "LName":"Hedt", "Email":"lhedt@hotmail.com", "Age":21, "FaveAnime":["Cowboy Bebop", "Spice and Wolf", "Log Horizon"]}
print(myUsefulDict["Age"])
> 21
print(myUsefulDict.keys())
> ["Username", "FName", "LName", "Email", "Age", "FaveAnime"]
# That should be enough to commit identity theft
```

If dictionaries look like JSON, or JSON looks like dictionaries, it's because it's a very useful structure, and easy to read.

Technically you can use all lists for values, and just append to the list, so you don't have to only have 1 value per key. Here's some code that brings everything we've learned together so far:

```python
# This is totally generic
input_list = ["distribution","smooth","toy","full","rural","cats","hapless","instinctive","rabbits","tremendous","important","jobless","discreet","stuff","slim","unbiased","available","pancake","question","flavor"]

myDict = {}
for word in input_list:
    if word[0] in myDict:
        myDict[word[0]].append(word)
    else:
        mydict[word[0]] = [word]
        
print(myDict['s'])
> ["smooth", "stuff", "slim"]

def get_vals_and_count(adict, key):
    return (adict[key], len(adict[key]))

print(get_vals_and_count(myDict, 's'))
> (["smooth", "stuff", "slim"], 3)
```

The tutors like to suggest that a dict is really good for notating the current count of say, words in a string, and it is, but it's waaaay more powerful than just that.

### A Note on Casing and Style

Technically, Python doesn't care what style function and variable names you use. Neither do I. Just be consistent.

More technically, the Python Style Guide, PEP8, suggests using function_names_like_this().

Doesn't matter, just give your variables good names.

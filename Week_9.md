# Week 9 Handouts

## Recursion

Recursion is a system of handling repetitive tasks through function calls. Generally speaking it isn't more powerful than Iteration (ie using For loops), but it's very often quite a bit neater and saves a bunch of variables. There are entire classes of programming languages that don't include looping structures like For and While (They're called Functional Languages and they tend to represent more Mathematical programming syntax), so it's not like Recursion isn't useful.

### What are functions?

So in Python, when we declare a function, it's generally a stand-in for either a repetitive piece of code, or a chunk of code we're going to use multiple times.

Gratuitous example:

```python
def get_filename(path: string):
    """
    Returns the name of the file inside a path string.
    If the path is a directory, returns the innermost folder name.
    """
    if path[-1] == "/":
        path = path[:-1]
    return path[path.rfind("/"):]
```

The above code can be used at any point below the "def" line in the code. The Python interpreter saves the function as "a chunk of code to execute in a stack frame when you see the function name after this point".

### Stack Frames

Stack Frames are like mini environments for a function to run. They get their own little memory space for their own variables and code, plus access to any variables in the global scope above them. A stack frame is created every time you run a function, and destroyed once a function is returned (or the end of the function is reached of there's no explicit return).

In code, when a function is called, the execution of the current code is paused until the value returned by that function is found (ie until the function returns). The return value is inserted in-place of the function call in the code (effectively), and then the code continues executing.

Basic example:

```python
def ret6():
    return 6

def noPurpose(isTrue):
    if isTrue:
        return 100
    return ret6()

if ret6() == 8:
    print(noPurpose(True))
else:
    print(noPurpose(False))
```

Is equivalent to the following after the function calls return. (The interpreter does this as it reads it, but I'm doing them all at once)

```python
if 6 == 8:
    print(100)
else:
    print(6)
```



Knowing this, we can take advantage of the call stack to do some cool language hacks (ie recursion)

### Calling Yourself by Name

So obviously we can call other functions inside our function, that's the entire structure of a programming language, that we grow its capabilities by combining basic operations.

But you can also call a function inside itself, which can be both helpful and dangerous, depending on how you write it.

Explaining how this works in a text file is a bit of a pain, so here's a sp00ky metaphor:

```quote
A child couldn't sleep, so her mother told a story about a little frog,
  who couldn't sleep, so the frog's mother told a story about a little bear,
     who couldn't sleep, so bear's mother told a story about a little weasel
       ...who fell asleep.
     ...and the little bear fell asleep;
  ...and the little frog fell asleep;
...and the child fell asleep.
```

You can see each layer changes slightly until the weasel finds a solution (ie sleep), and from there, all of the animals above also find sleep until the initial problem is solved.

Each story is like another recursive call, and each sleep is a return statement.

### The Danger Zone

Like any loop, recursion is only useful if it has an end point, otherwise you just have an infinite shitfest on your hands, which isn't so pretty.

Take for example:

```python
def loopForever(message: int):
    print(message)
    loopForever(message + 1)
    
loopForever(1)
```

The above function will print to about 1000 before it throws a RecursionDepth exception, which is not that high, but theoretically the stack will run until you run out of memory on your machine.

### Base + Remote

The simplest solution to not reaching stack overflow is simply to check for some kind of "base case" that the recursive function should try to work to. Think of it like a spiral staircase, the goal is to hit the bottom, and each step should get you closer to it.

Generally speaking then, the remote should be looking to work on a smaller part of the problem space than the function that called it.

Here's an example of the "Ackermann function", a well known problem where the sample space doesn't always get smaller. Ackermann() is known to always terminate, but there are no speed guarantees. In fact, some inputs are known to take longer than the lifetime of the universe to complete!

```python
def ackermann(m, n):
    if m == 0:
        return n + 1
    elif m > 0 and n == 0:
        return ackermann(m - 1, 1)
    elif m > 0 and n > 0:
        return ackerman(m - 1, ackermann(m, n - 1))
    else:
        print("ACK not defined for negative inputs!")
        exit(1)
```

Ackermann is a bit of a mathematical oddity, it's not all the useful in real life. Below are some useful examples of Recursion and Iterative versions of those recursive functions:

```python
def factorial_rec(x):
    """
    This is a recursive function
    to find the factorial of an integer
    """

    if x == 1:
        return 1
    else:
        return (x * factorial_rec(x-1))

num = 4
print("The factorial of", num, "is", calc_factorial(num))
```

```python
def factorial_iter(x):
    """
    This is an ierative function
    to find the factorial of an integer
    """
    fact = 1
    while x > 0:
        fact *= x
        x -= 1
        
    return fact
```

```python
def binarySearch_rec(arr, l, r, x): 
    """
    Recursive binary search algorithm
    Returns index of x in arr if present, else -1 
    """
  
    # Check base case 
    if r >= l: 
        mid = l + (r - l)/2
  
        # If element is present at the middle itself, return the index
        if arr[mid] == x: 
            return mid 
          
        # If element is smaller than mid, then it can only be present in left half
        elif arr[mid] > x: 
            return binarySearch(arr, l, mid-1, x) 
  
        # Else the element can only be present in right half, so search there 
        else: 
            return binarySearch(arr, mid+1, r, x) 
  
    else: 
        # Element is not present in the array, return a failure
        return -1
```

```python
def binarySearch_iterb(arr, l, r, x): 
    """
    Iterative Binary Search Function 
    It returns location of x in given array arr if present, else returns -1 
    """
    while l <= r: 
  
        mid = l + (r - l)/2; 
          
        # Check if x is present at mid 
        if arr[mid] == x: 
            return mid 
  
        # If x is greater, ignore left half 
        elif arr[mid] < x: 
            l = mid + 1
  
        # If x is smaller, ignore right half 
        else: 
            r = mid - 1
      
    # If we reach here, then the element was not present 
    return -1
  
```

```python
def partition(arr,low,high): 
    """
    This function takes last element as pivot, places the pivot element at its correct 
    position in sorted array, and places all smaller (smaller than pivot) 
	to left of pivot and all greater elements to right of pivot 
    """
    i = (low-1)         # index of smaller element 
    pivot = arr[high]     # pivot 
  
    for j in range(low , high): 
        
        # If current element is smaller than or equal to pivot 
        if   arr[j] <= pivot: 
            # increment index of smaller element 
            i = i+1 
            arr[i],arr[j] = arr[j],arr[i] 
  
    arr[i+1], arr[high] = arr[high], arr[i+1] 
    return ( i+1 ) 
  
def quickSort_rec(arr,low,high): 
    """
    The main function that implements QuickSort 
		arr[] --> Array to be sorted, 
		low  --> Starting index, 
		high  --> Ending index 
    """
    if low < high: 
  
        # pi is partitioning index, arr[p] is now at right place 
        pi = partition(arr,low,high) 
  
        # Separately sort elements before partition and after partition 
        quickSort(arr, low, pi-1) 
        quickSort(arr, pi+1, high) 
        

def quickSortIterative(arr,l,h): 
    """
    Function to do Quick sort 
    	arr[] --> Array to be sorted, 
    	l  --> Starting index, 
		h  --> Ending index 
    """
    # Create an auxiliary stack 
    size = h - l + 1
    stack = [0] * (size) 
  
    # initialize top of stack 
    top = -1
  
    # push initial values of l and h to stack 
    top = top + 1
    stack[top] = l 
    top = top + 1
    stack[top] = h 
  
    # Keep popping from stack while is not empty 
    while top >= 0: 
  
        # Pop h and l 
        h = stack[top] 
        top = top - 1
        l = stack[top] 
        top = top - 1
  
        # Set pivot element at its correct position in 
        # sorted array 
        p = partition( arr, l, h ) 
  
        # If there are elements on left side of pivot, 
        # then push left side to stack 
        if p-1 > l: 
            top = top + 1
            stack[top] = l 
            top = top + 1
            stack[top] = p - 1
  
        # If there are elements on right side of pivot, 
        # then push right side to stack 
        if p+1 < h: 
            top = top + 1
            stack[top] = p + 1
            top = top + 1
            stack[top] = h 
```

As you can see with the Quicksort implementation, sometime recursion is way neater than iteration.

### Takeaway

Sometimes, recursion is way neater than iteration, and with a bit of practice, it's not too scary to use. Generally if you have a function you think might go a lot of recursive calls deep, like if you were to print out every character of a 10000 character string, iteration is a better choice in Python because of the stack depth limit, but this number is not set in most languages. Haskell, in particular, is heavily optimised for recursion, and can go millions of stack frames deep.
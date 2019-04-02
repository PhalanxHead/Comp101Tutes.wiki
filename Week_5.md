# Week 5 Handout - The Midsem

A series of practice questions you (should be able to) can do before the big day. 

(Disclaimer: Form may or may not resemble the real midsem. If not, don't blame me.)

## What's it testing?

Can you read python? Can you debug it (ie make a change to fix unexpected behaviour)? Can you write it?

Of writing it: If you get a "write a function" question and you panic on syntax, or the exact way to do something, describe the broad steps in comments. Don't leave questions blank.

## Questions

#### 1. Write down the output of the following scripts. If there's an error, write down what it is.

```python
musicals = ["A Very Potter Musical", "FireBringer", "Holy Musical BMan"]
actors = ["Joe Walker", "Lauren Lopez", "Joey Richter"]
company = "Starkid"
```

a) 

```python
print(musicals[2])
```

<details>
<summary>Answer</summary>

```
Holy Musical Batman
```

</details>

b)

```python
print(actors[-1])
```

<details>
<summary>Answer</summary>

```
Joey Richter
```

</details>

c)

```python 
print(musicals[6])
```

<details>
<summary>Answer</summary>

```
IndexError: list index out of range
```

</details>

d)

```python
for num in range(len(musicals)):
    print("{0} wrote the musical \"{1}\", which was first performed with \"{2}\"".format(
    	company, musicals[num], actors[num]
    ))
```
<details>
<summary>Answer</summary>

```
Starkid wrote the musical "A Very Potter Musical", which was first performed with "Joe Walker"
Starkid wrote the musical "FireBringer", which was first performed with "Lauren Lopez"
Starkid wrote the musical "Holy Musical BMan", which was first performed with "Joey Richter"
```

</details>

e)

```python
num = 0
while not ("H" in musicals[num]):
    if not ("t" in actors[num]):
        print(musicals[num] + " : " + actors[num])
    num += 1
print(num)
```
<details>
<summary>Answer</summary>

```
A Very Potter Musical : Joe Walker
FireBringer : Lauren Lopez
2
```

</details>

#### 2. What does the function below output for each of the following?

```python
def less_than_10_diff(num1, num2):
    if num1 - num2 > 10:
        return False
    elif num2 - num1 < 10:
    	return True
    else:
        return 10
```

a)

```python
print(less_than_10_diff(28, 26))
```

<details>
<summary>Answer</summary>

```
True
```

</details>

b)

```python
print(less_than_10_diff(26, 15))
```

<details>
<summary>Answer</summary>

```
False
```

</details>

c)

```python
print(less_than_10_diff(5, -4))
```

<details>
<summary>Answer</summary>

```
True
```

</details>

d)

```python
print(less_than_10_diff(-4, 5))
```

<details>
<summary>Answer</summary>

```
True
```

</details>

e)


```python
print(less_than_10_diff(-5, 5))
```

<details>
<summary>Answer</summary>

```
10
```

</details>

#### 3. There are 5 syntax errors in the following code. Circle them, and re-write the lines below.

```python
user = (1, "Joe" "Rich", '30/04/1930', 10000, "root_pasword")

print("User ID = {}".format(user[0]))
print("User Name = " + user(1) + " " user[2])
printf("User Bday: {bday}".format(bday=user[3]))
print("User Cash $" user[4]/100)

if user[5] == "root_password"
    print("Logged in")
```

<details>
<summary>Answer</summary>

```
user = (1, "Joe", "Rich", '30/04/1930', 10000, "root_password")

print("User Name = " + user[1] + " " + user[2])
print("User Bday: {bday}".format(bday=user[3]))
print("User Cash $" +  str(user[4]/100))

if user[5] == "root_password":

```

</details>

#### 4. IDK lol a Madlibs question

#### 5. Write a function `myMax(lst)` to find the largest number in a list. Don't use the .max() method.

<details>
<summary>Answer</summary>

```python
def myMax(lst):
	currMax = lst[0]
    for num in lst[1:]:
        if num > currMax:
            currMax = num
    return currMax
```

</details>
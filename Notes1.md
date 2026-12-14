## **AI study notes**

## Tutorials - https://www.learnpython.org/

Python has many functions, and each function defines its own parameters. There is no single universal list of keyword parameters.

A **keyword argument** is an argument passed to a function using its parameter name.

## **1. Common keyword arguments for interviews**

| Function      | Keyword parameters            | Example                      |
| ------------- | ----------------------------- | ---------------------------- |
| `print()`     | `sep`, `end`, `file`, `flush` | `print(1, 2, sep="-")`       |
| `sorted()`    | `key`, `reverse`              | `sorted(nums, reverse=True)` |
| `list.sort()` | `key`, `reverse`              | `nums.sort(reverse=True)`    |
| `min()`       | `key`, `default`              | `min(nums, default=0)`       |
| `max()`       | `key`, `default`              | `max(nums, default=0)`       |
| `enumerate()` | `start`                       | `enumerate(nums, start=1)`   |
| `sum()`       | `start`                       | `sum(nums, start=10)`        |
| `zip()`       | `strict`                      | `zip(a, b, strict=True)`     |

These are particularly useful for coding assessment.


```
print (a, end=' ') ## prints value a and appends a space
```

## **2. Positional vs. keyword arguments**

Consider this function:

```
def calculate(a, b, operation="add"):    if operation == "add":        return a + b    return a - b
```

**Positional arguments** are assigned according to their order.

```
calculate(10, 5, "subtract")
```

**Keyword arguments** are assigned according to their parameter names.

```
calculate(a=10, b=5, operation="subtract")
```

**Mixed arguments** are also possible.

```
calculate(10, 5, operation="subtract")
```

All three return `5`.

## **3. Python terminology**

| Concept                 | Example                                      |
| ----------------------- | -------------------------------------------- |
| Parameter               | `operation` in the function definition       |
| Argument                | `"subtract"` passed to the function          |
| Keyword argument        | `operation="subtract"` in the function call  |
| Default parameter value | `operation="add"` in the function definition |

## **4. How to discover a function's parameters**

Use Python's built-in `help()` function.

```
help(print)help(sorted)help(enumerate)
```

For Capital One, I would particularly focus on `key`**&#x20;and&#x20;**`reverse`**&#x20;in sorting**, including how to use lambda functions.

```
employees = [("Alice", 30), ("Bob", 25), ("Carol", 35)]sorted(employees, key=lambda x: x[1], reverse=True)
```

Output:

```
[("Carol", 35), ("Alice", 30), ("Bob", 25)]
```

This is a very useful pattern for coding interviews.


## **5. Ways to initialize python strings**

```
String1 = 'String1 in Single Quotes'
print(String1)
 
String2 = "String2 in Double Quotes"
print(String2)
 
String3 = '''String3 in Three Single Quotes'''
print(String3)
 
String4 = '''String4  Three quotes
         allow
         multi-line'''
print(String4)

print("Characters between 3rd and 3rd-last index: ")
print(String1[3:-3])
```

## **6. To initialize other datatypes**


| Constructor | Literal | Data type  |
| ----------- | ------- | ---------- |
| `str()`     | `""`    | String     |
| `list()`    | `[]`    | List       |
| `dict()`    | `{}`    | Dictionary |
| `tuple()`   | `()`    | Tuple      |
| `set()`     | —       | Set        |
| `int()`     | `0`     | Integer    |

**Remember:** To create an empty set, use `set()`. Empty braces `{}` create a dictionary.

```
# to reverse
myString = 'test'
print (myString[::-1])

# slicing
letters = ['a','b','c','d','e','f','g','h','i']
print("List of letters: ")
print(letters)
 
print('Slice "[2:7]" from index 2 till before index 7')
print(letters[2:7])
print('Slice "[2:-4]" from index 2 till before index -4')
print(letters[2:-4])
print('Slice "[-4:-1]" from index -4 till before index -1')
print(letters[-4:-1])
print('Slice "[-6:8]" from index -6 till before index 8')
print(letters[-6:8])
 
print('Slice "[7:2]" from index 7 till before index 2')
print('no element in this wrongly ordered index values')
print(letters[7:2])
print('Slice "[-2:-4]" from index -2 till before index -4')
print('no element in this wrongly ordered index values')
print(letters[-2:-4])


```

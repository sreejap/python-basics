## AI generated notes
## **1. Python Lists and sorting for interviews**

To sort a list in Python, use the list.sort() method to modify the list in place or the sorted() function to return a new sorted list while keeping the original unchanged. [1] (https://docs.python.org/3/howto/sorting.html)

1. Basic Sorting (sort() vs. sorted())

• Modify in place. Use .sort() when you do not need the original order. It returns None. [1] (https://docs.python.org/3/howto/sorting.html)
python
numbers = [5, 2, 9, 1]
numbers.sort()
# numbers is now [1, 2, 5, 9]
Use code with caution.
• Create a new list. Use sorted() to preserve the original list. It works on any iterable (lists, tuples, strings, etc.). [1] (https://www.youtube.com/watch?v=BUsmwsk8Des&vl=en&t=52), [2] (https://realpython.com/python-sort/), [3] (https://docs.python.org/3/howto/sorting.html)
python
numbers = [5, 2, 9, 1]
new_numbers = sorted(numbers)
# new_numbers is [1, 2, 5, 9]; numbers is still [5, 2, 9, 1]
Use code with caution.

2. Sorting in Descending Order

Pass reverse=True to either .sort() or sorted() to sort from highest to lowest or Z to A. [1] (https://www.youtube.com/watch?v=BUsmwsk8Des&vl=en&t=52)
python
words = ["banana", "apple", "cherry"]
words.sort(reverse=True)
# words is now ['cherry', 'banana', 'apple']
Use code with caution.

3. Custom Sorting with key

Use the key parameter to pass a function that transforms each element before comparison. [1] (https://www.w3schools.com/python/ref_list_sort.asp), [2] (https://www.youtube.com/watch?v=JTifXLyLEcc&t=2)
• Sort by string length.python
words = ["fig", "apple", "banana"]
sorted_words = sorted(words, key=len)
# ['fig', 'apple', 'banana']
Use code with caution.
• Case-insensitive alphabetical sort.python
words = ["banana", "Apple", "cherry"]
words.sort(key=str.lower)
# ['Apple', 'banana', 'cherry']
Use code with caution.
• Sort a list of dictionaries or tuples. Use a lambda function (or operator.itemgetter) to target a specific field. [1] (https://stackoverflow.com/questions/3398589/sorting-a-list-of-lists-in-python), [2] (https://docs.python.org/3/howto/sorting.html)
python
users = [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}]
users.sort(key=lambda user: user["age"])
# [{'name': 'Bob', 'age': 25}, {'name': 'Alice', 'age': 30}]
Use code with caution.
For additional examples and multi-level sorting techniques, see the official Python Sorting Techniques Documentation or GeeksforGeeks' Python List Sorting Guide. [1] (https://www.geeksforgeeks.org/python/sort-a-list-in-python/), [2] (https://docs.python.org/3/howto/sorting.html)


## Adding lists
```
matrixA = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]
matrixB = [ [10,12,13,14],
            [15,16,17,18],
            [19,20,21,22] ]
matrixC = matrixA + matrixB # Adding matrix A and matrix B
 
print("Matrix:",matrixA)
print("Matrix:",matrixB)
print("Matrix:",matrixC) # prints Matrix: [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12], [10, 12, 13, 14], [15, 16, 17, 18], [19, 20, 21, 22]]
```

```
# program output
a = ['a','b','c','d','e','f','g','h','i']
for i in range(-2,2):
   print(a[i], end=' ')

# h i a b is the output - The values at index  −2, −1, 0, and 1 (in the same order) are shown.

```


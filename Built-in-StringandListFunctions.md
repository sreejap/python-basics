Python provides various built-in functions for dealing with strings. These functions are collectively called string methods.

```
is methods

The isalnum() method returns True if all characters in the string are alphanumeric.
The isalpha() method returns True if all characters in the string are in the alphabet.
The isdigit() method returns True if all characters in the string are digits.
The islower() method returns True if all characters in the string are lowercase.
The isspace() method returns True if all characters in the string are white spaces. The white spaces include simple spaces, tabs, and newline characters.
The istitle() method returns True if the string follows the rules of the title.
The isupper() method returns True if all characters in the string are uppercase.
```


```
Methods related to case changes

The capitalize() method converts the first character of the string to uppercase.
The lower() method converts all characters in the string to lowercase.
The swapcase() method swaps the letter case of the characters in a string—lowercase becomes the uppercase and vice versa.
The title() method converts the first character of each word to uppercase.
The upper() method converts all characters in a string to uppercase.
```

```
Search related methods

The endswith() method checks for text at the end of a string and returns True or False.
The find() method searches for text in the string and returns the index of the first occurrence.
The rfind() method searches for text in the string and returns the index of the last occurrence.
The count() method searches for text in the string and returns the number of occurrences.
The replace() method searches for all occurrences of a text in the string, replaces it with different text, and returns the new string after replacement.
The startswith() method checks for text at the start of a string and returns True or False.
```

```
# The value-inserting methods#

a = [1,2,3]
b = [8,9]
print("List a:",a)
print("List b:",b)

print("\nAppending 4 in list a")
a.append(4) # Appending 4 in list a
print("List a:",a)

print("\nAppending complete list b as sublist in a ")
a.append(b) # Appending complete list b as sublist in a 
print("List a:",a)
print("List b:",b)

print("\nCreating a new copy of list b in list c")
c = b.copy() # Creating a new copy of list b in list c
print("List b:",b)
print("List c:",c)

print("\n Referencing: list d is an other name of list b")
d = b # Referencing: list d is an other name of list b
print("List d:",d)

print("\n Appends all members of b to list c")
c.extend(b) # Appends all members of b to list c
print("List c:",c)

print ("\nInserting 15 at index 1 in list b")
b.insert(1,15)# Inserting 15 at index 1 in list b
print("List b:",b)
print("List d:",d)

# The value-removing methods

# The clear() method removes all the elements from the list.
# The pop() method removes an element from a specified position in the list.
# The remove() method removes the first occurrence of a specified value from the list.

d = [1,2,3,4,5,6]
print("list d:",d)
print("\nRemoving value at index 1 from list d using pop() function")
d.pop(1) # Removing value at index 1 from list d using pop() function
print(d)

print("\nRemoving the value 3 from list d using remove() function")
d.remove(3) # Removing the value 3 from list d using remove() function
print(d)

print("\nRemoving all values list d using clear() function")

d.clear() # Removing all values list d using clear() function
print(d)

# search related methods

e = [1,1,3,40,4,4,4,5]
print('The original list:',e)
print("The number of 1s in the list:",e.count(1))
print('The index of 40 in the list:',e.index(40))

# arrangement related methods
f = [1,1,30,40,4,4,40,5]
print('The original list:',f)
f.reverse()
print('The list after reversing the elements:',f)
f.sort()
print('The list after sorting in increasing order:',f)




```


- Global variables: Variables defined in the global scope are called global variables. 
- They can be read from any part of the program, including inside functions and classes. However, if you want to modify a global variable from within a function, you must explicitly declare it as global inside the function; otherwise, Python will treat it as a local variable.

- Namespace: In Python, the global scope is also a namespace. This means that all global variables belong to the global namespace. 
- When you refer to a variable in your code, Python searches the local namespace first (inside the function or class method from which you’re accessing the variable). 
- If it doesn’t find the variable there, it then searches the global namespace. If the variable is not found in the global namespace, Python raises a NameError.

```
planet = "Earth"

def print_planet():
    print("We live on", planet)

print_planet()  

def change_planet():
    global planet  
    planet = "Mars"

change_planet()
print_planet()
# In this example, planet is a global variable. The print_planet function reads the global variable and prints its value.
# The change_planet function modifies the global variable planet after declaring it as global within the function. This change is reflected when print_planet is called again, demonstrating how the global variable can be accessed and modified from anywhere in the program.

```

- Mutable data types - lists, dictionaries and sets
- Immutable data types - tuples and strings


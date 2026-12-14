
-- Global variables: Variables defined in the global scope are called global variables. 
-- They can be read from any part of the program, including inside functions and classes. However, if you want to modify a global variable from within a function, you must explicitly declare it as global inside the function; otherwise, Python will treat it as a local variable.

-- Namespace: In Python, the global scope is also a namespace. This means that all global variables belong to the global namespace. 
-- When you refer to a variable in your code, Python searches the local namespace first (inside the function or class method from which you’re accessing the variable). 
-- If it doesn’t find the variable there, it then searches the global namespace. If the variable is not found in the global namespace, Python raises a NameError.

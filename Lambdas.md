- Anonymous functions are called lambda functions and are declared using the lambda keyword.
- They make the code concise for simple operations and promote readability. It is a good practice to assign them to a variable. However, there will be scenarios where they may be used without first being assigned to a variable.



```
triple = lambda num : num * 3  # Assigning the lambda to a variable
print(triple(10))  # Calling the lambda and giving it a parameter

# num is parameter in the above, which is optional for lambda

```
```
# Calculator
def calculator(operation, n1, n2):
    return operation(n1, n2)  # Using the 'operation' argument as a function

# 10 and 20 are the arguments.
result = calculator(lambda n1, n2: n1 * n2, 10, 20)
# The lambda multiplies them.
print(result)

print(calculator(lambda n1, n2: n1 + n2, 10, 20))

```

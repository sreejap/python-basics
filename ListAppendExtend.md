## AI notes - In Python, append() adds its entire argument as a single element to the end of a list, whereas extend() unpacks an iterable and adds each of its elements individually. Both methods modify the original list in place and return None
```
nums = [1, 2, 3]
nums.append([4, 5])
# Result: [1, 2, 3, [4, 5]]  (length is 4)

nums = [1, 2, 3]
nums.extend([4, 5])
# Result: [1, 2, 3, 4, 5]    (length is 5)
```

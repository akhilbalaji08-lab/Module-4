# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")<img width="1157" height="227" alt="742803303-f0bb6335-3b33-440d-89b0-6eec13206008" src="https://github.com/user-attachments/assets/15ba405e-9781-4713-b1fe-fca7d92ccbf0" />

```

## Output
<img width="1157" height="227" alt="742803303-f0bb6335-3b33-440d-89b0-6eec13206008" src="https://github.com/user-attachments/assets/8abc3cac-9e9d-4a50-8785-f915686a9ec5" />




## Result
Thus, the Python program to handle IndexError using the try-except block was successfully implemented, preventing abnormal program termination.




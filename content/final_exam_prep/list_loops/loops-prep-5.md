## Loops 5

### Goal: Compare different types of loops

Consider this list of numbers:
```python
numbers = [43, 6, 78, 2, 6, 0, 54, 23, 1, 17]
```

We want to print every 3rd number like:
```text
43
2
54
17
```

#### 5.1 For Loop With Indexes
Write a function called skip1 that has a parameter for a list of numbers and prints every 3rd number. Your function must work for any length of list. Use a for-loop with an index and range like:

```python
for i in range(...):
```

#### 5.2 Foreach Loop
Write a function called skip2 that has a parameter for a list of numbers and prints every 3rd number. Your function must work for any length of list. Use a for-loop like:

```python
for num in numbers:
```

#### 5.3 Enumeration Loop
Write a function called skip3 that has a parameter for a list of numbers and prints every 3rd number. Your function must work for any length of list. Use a loop with enumerate like:

```python
for i, num in enumerate(numbers):
```

### Analysis
- Did each of the for loops work properly?  
- Which version was the easiest to write?


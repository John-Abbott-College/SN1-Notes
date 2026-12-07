## Loops 3

### Goal: Compare different types of loops

Consider these two lists of numbers:
```python
nums1 = [2, 2, 4]
nums2 = [9, 9]
```

We want to detect whether all of the items in a list are identical. For an empty list, the result should be **True**.

Expected result for nums1: ______________  
Expected result for nums2: ______________ 


#### 3.1 For Loop With Indexes
Write a function called same1 that has a parameter for a list of values and returns True if all items in the list are identical, and False otherwise. Use a for-loop with an index and range like:

```python
for i in range(...):
```

#### 3.2 Foreach Loop
Write a function called same2 that has a parameter for a list of values and returns True if all items in the list are identical, and False otherwise. Use a for-loop like:

```python
for num in numbers:
```

#### 3.3 Enumeration Loop
Write a function called same3 that has a parameter for a list of values and returns True if all items in the list are identical, and False otherwise. Use a for-loop with enumerate like:

```python
for i, num in enumerate(numbers):
```


### Analysis
Run each of your 3 functions twice (once with nums1 and once with nums2) and check your results:

| Function | nums1 Result | nums2 Result |
|----------|--------------|--------------|
| same1    |              |              |
| same2    |              |              |
| same3    |              |              |

- Did each of the for loops work properly?  
- Which version was the easiest to write?


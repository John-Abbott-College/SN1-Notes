## Loops 2

### Goal: Compare different types of loops

Consider this list of cities (yes, London appears twice on purpose):
```python
cities = ["Montreal", "Toronto", "London", "London", "Paris"]
```

We want to detect whether there are any values repeated sequentially. For an empty list, the result should be **False**.

In the list above, "London" appears twice in a row so the result would be **True**.


#### 2.1 For Loop With Indexes
Write a function called check1 that has a parameter for a list of values and returns True if there are two identical adjacent items in the list (like the "London" which appears right after "London"), and False otherwise. Use a for-loop with an index and range like:

```python
for i in range(...):
```

#### 2.2 Foreach Loop
Write a function called check2 that has a parameter for a list of values and returns True if there are two identical adjacent items in the list, and False otherwise. Use a for-loop like:

```python
for num in numbers:
```

#### 2.3 Enumeration Loop
Write a function called check3 that has a parameter for a list of values and returns True if there are two identical adjacent items in the list, and False otherwise. Use a for-loop with enumerate like:

```python
for i, num in enumerate(numbers):
```


### Analysis
- Did each of the for loops work properly?  
- Which version was the easiest to write?


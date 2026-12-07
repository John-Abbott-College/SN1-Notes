## Loops 4

### Goal: Compare different types of loops

Consider this list of cities (yes, London appears twice on purpose):
```python
cities = ["Montreal", "Toronto", "London", "London", "Paris"]
distances = [0, 505, 5237, 5237, 5520]
```

We want to print a list of city names with their distances in km (from Montreal) like:  
```text
Montreal 0
Toronto 505
London 5237
etc...
```


#### 4.1 For Loop With Indexes
Write a function called distance1 that has parameters for a list of strings and a list of numbers and prints the 1st string with the 1st number, then the 2nd string with the 2nd number etc. Use a for-loop with an index and range like:

```python
for i in range(...):
```

#### 4.2 Foreach Loop
Write a function called distance2 that has parameters for a list of strings and a list of numbers and prints the 1st string with the 1st number, then the 2nd string with the 2nd number etc. Use a for-loop like:

```python
for num in numbers:
```

#### 4.3 Enumeration Loop
Write a function called distance3 that has parameters for a list of strings and a list of numbers and prints the 1st string with the 1st number, then the 2nd string with the 2nd number etc. Use a loop with enumerate like:

```python
for i, num in enumerate(numbers):
```

#### 4.4 Zip Loop
Write a function called distance4 that has parameters for a list of strings and a list of numbers and prints the 1st string with the 1st number, then the 2nd string with the 2nd number etc. Use a loop with zip like:

```python
for a, b in zip(list_a, list_b):
```

### Analysis
- Did each of the for loops work properly?  
- Which version was the easiest to write?


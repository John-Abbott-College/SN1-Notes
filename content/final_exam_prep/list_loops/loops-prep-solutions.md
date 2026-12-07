---
title: Solutions
---

<style>
.container {
  display: grid;
  grid-template-columns: 1fr 1fr; /* Creates two equal-width columns */
  gap: 20px;                      /* Adds space between the columns */
}

.column {
  padding: 20px;
}

.hljs {
    padding: 0 !important;
}

pre:not(.hljs), pre.hljs code > div {
    padding: 4px !important;
}
</style>

## Loops 1

#### 1.1
```python
def loop1(cities):
    for i in range(len(cities)):
        print(cities[i])
```

#### 1.2
```python
def loop2(cities):
    for city in cities:
        print(city)
```

#### 1.3
```python
def loop3(cities):
    for i, city in enumerate(cities):
        print(city)
```

## Loops 2

#### 2.1
```python
def check1(values):
    for i in range(1, len(values)):
        if values[i] == values[i - 1]:
            return True
    return False
```
```python
def check1(values):
    for i in range(0, len(values) - 1):
        if values[i] == values[i + 1]:
            return True
    return False
```

<div style="page-break-after: always;"></div>

#### 2.2
```python
def check2(values):
    previous = None
    first = True
    for value in values:
        if not first and value == previous:
            return True
        previous = value
        first = False
    return False
```

#### 2.3
```python
def check3(values):
    for i, value in enumerate(values):
        if i > 0 and value == values[i - 1]:
            return True
    return False
```


## Loops 3

Expected result for nums1: `False`  
Expected result for nums2: `True`

#### 3.1
```python
def same1(values):
    for i in range(1, len(values)):
        if values[i] != values[0]:
            return False
    return True
```

<div style="page-break-after: always;"></div>

#### 3.2
```python
def same2(values):
    if len(values) == 0:
        return True
    first = None
    for value in values:
        if first == None:
            first = value
        if value != first:
            return False
    return True
```

#### 3.3
```python
def same3(values):
    for i, value in enumerate(values):
        if value != values[0]:
            return False
    return True
```
## Loops 4

#### 4.1
```python
def distance1(cities, numbers):
    for i in range(len(cities)):
        print(cities[i], numbers[i])
```

#### 4.2
```python
def distance2(cities, numbers):
    i = 0
    for city in cities:
        print(city, numbers[i])
        i = i + 1
```
<div style="page-break-after: always;"></div>

#### 4.3
```python
def distance3(cities, numbers):
    for i, city in enumerate(cities):
        print(city, numbers[i])
```

#### 4.4
```python
def distance4(cities, numbers):
    for city, number in zip(cities, numbers):
        print(city, number)
```

## Loops 5

#### 5.1
```python
def skip1(numbers):
    for i in range(0, len(numbers), 3):
        print(numbers[i])
```
```python
def skip1(numbers):
    for i in range(len(numbers)):
        if i % 3 == 0:
            print(numbers[i])
```

#### 5.2
```python
def skip2(numbers):
    count = 0
    for num in numbers:
        if count % 3 == 0:
            print(num)
        count += 1
```

#### 5.3
```python
def skip3(numbers):
    for i, num in enumerate(numbers):
        if i % 3 == 0:
            print(num)
```
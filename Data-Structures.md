# Array/List
## C
## C++
## C#
## Java
## Python
* List represents Array in Python. Unlike C/C++/Java, declare List in Python using `[ ]` instead of `{ }`.
* Python support many useful built-in functions to work with List: `len()`, `sort()`, `append()`, `insert()`, `pop()`, `del()`.
* Items in List could in different types
* List is mutable (i.e., items could be changed in-place)
* Every collection type could be converted to list

```python
>>> L = [123, 'abc', {"key": "value"}]
>>> L[0]
123
>>> L[-1] #last value
"key":"value"
>>> L[:-1] #slicing
[123, 'abc']
>>> L + [4, 5, 6] #concat
[123, 'abc', 4, 5, 6]
```
### Sorting List
Syntax:
```python
list.sort(reverse=True|False, key=myFunc)
```
* Ascending is the default sort order (`reverse=True`). To sort by descending use `reverse=False`.
* Default number comparison using `<`, `>' on the value on the List. To use a customized comparison function, assign key value to the function name.

```python
cars = ['Ford', 'BMW', 'Volvo']
cars.sort(reverse=True)
```
Sort by a customized function
```python
def myFunc(e):
  return len(e)
cars = ['Ford', 'Mitsubishi', 'BMW', 'VW']
cars.sort(key=myFunc)
```
### Reverse List
```python
>>> A = [1, 2, 3]
>>> A[::-1]
[3, 2, 1]
```
### Searching an item in List
```python
>>> A = [1, 2, 3]
>> 2 in A
True
>> 5 in A
False
```
### Convert collection to list
```python
str = "This is string"
tuple = (1, 2, 3, 4, 5)
set = {1, 2, 3, 4, 5}
coll = {"key1": "val1", "key2":"val2", "key3":"val3"}

arr_str = list(str) 
arr_tuple = list(tuple)
arr_set = list(set)
arr_coll_key = list(coll.keys())
arr_coll_val = list(coll.values())
```

*** Python Tuple***

* Python supports a special data structure similar to List called Tuple. Init a tuple using `( )`
* Tuple is ***immutable*** while List is mutable
* Access to Tuple usually using the index, while accessing to List use iterators.

Some examples:
```python
empty = () #empty tuple
t = (1, 2, 3, 4) #init a tuple
t2 = 1, 2, 3, 4 # brackets are not required when init
print(t2[1]) # access an items in tuple using index
sorted(t2, reverse=True) # noted that sorted() return List
t2.sort() # Error, Tuple doesn't have build-in sort()
```
## Ruby
## Javascript

# Set
## C++
## C#
## Java
## Python
## Ruby
## Javascript

# Dictionary (associated array)
## C++
## C#
## Java
## Python
* Dictionary in Python is declared with `{ }`
* Mutable
```python
D = {"key1" : "val1", "key2" : "val2", "key3" : "val3"}
val = D["key2"] #val = "val2"
D["key2"] = "val4' # Dictionary is mutable
keys = list(D) #Return a list of keys

# Looping by key value
for k, v in D.items():
  print(k, v)
```
* Sorting
Use `sorted()` function that returns a List of sorted tuple.

***Sort by key v.s. by value:***
The default sorted() function on items() is sorted by key and return a List of tuples:
```python
>>>D = {"key1": 2, "key3": 5, "key2":1, "key4":4}
>>> S = sorted(D.items())
>>> S
[('key1', 2), ('key2', 1), ('key3', 5), ('key4', 4)]
>>> D #sorted doesn't modify the input
{'key1': 2, 'key3': 5, 'key2': 1, 'key4': 4}
>>> S[1] #access to sorted List
('key1', 2)
>>> S[1][1] # access to value of an item in sorted list
2
```
To sort by value, assign lambda function to key parameter in sorted() function
```python
>>> S2 = sorted(D.items(), key=lambda x: x[1], reverse = True) # Sorted by value
[('key3', 1), ('key1', 3), ('key2', 4)]
```
## Ruby
## Javascript

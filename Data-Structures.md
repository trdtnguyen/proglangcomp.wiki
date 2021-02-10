# Array/List
## C
## C++
## C#
## Java
### Typical array
```java
import java.util.Arrays;
import java.util.Collections;

public static void main(String[] args){
   char lexeme[100]; // compile error
   char[] lexeme = new char[100]; //ok, fixed array declaration
   int [] int_arr = [1, 5, 2, 4, 3];

   Arrays.sort(int_arr); //ascending sort
   Arrays.sort(int_arr, Collections.reverseOrder()); //descending sort   
}
```

* Java use `Vector` and `ArrayList` to represent arrays.
* Both `Vector` and `ArrayList` implement array in their cores and are flexible size array.
* Both are mutable.
* The key difference between them is the way each increase size when become full. `Vector` increases double current size ***synchronizely*** while `ArrayList` increas half current size ***asynchronizely***. Since, `ArrayList` increase size asynchronizely, it has better performance compare to `Vector` but not thread-safe.

Task | ArrayList | Vector
-------- | ------ | ---------
Construction | | Vector v = new Vector()
size, capacity | | size(), capacity() 
Set | | set(int, Object), setElementAt(Object, int)
Get | | elementAt(int)
first/last | | firstElement(), lastElement()
Add item | | add(Object), add(int, Object), addElement(Object)
Remove item | | remove(int), remove(Object), removeElement(Object), removeElementAt(int)
Searching | | contains(Object), indexOf(Object), indexOf(Object, int)
Sorting | | sort(),  Collections.sort(arraylist, Collections.reverseOrder())
to array | | toArray()
to string | | toString()
clone || clone()
```java
public static void main(String[]args){
		Scanner sc = new Scanner(System.in);
		//create list manually
		List<String> list = new ArrayList<String>();

		list.add("Google");
		list.add("Amazon");
		list.add("Microsoft");
		list.add("Oracle");

		// create list from the constructor
		List<String> list2 = Arrays.asList("Google", "Amazon", "Microsoft", "Oracle");
                // create a list from cloning the exist list
                ArrayList<String> list3 = (ArrayList<String>)list.clone();

		//Get-Set
		String str = list.get(2); //get an item at index
		list.set(2, "Facebook"); //set an item at index to an input value

		/*Various iterating methods*/
		System.out.println("Method 1: Manualy for loop with int iterator");
		for (int i = 0; i < list.size(); i++){
			System.out.println(list.get(i));
		}

		System.out.println("Method 2: New enhanced for loop");
		//this is the most common method to loop through the collection
		for (String temp : list){
			System.out.println(temp);
		}

		System.out.println("Method 3: Use iterator");
		Iterator<String> it = list.iterator();
		while (it.hasNext()){
			System.out.println(it.next());
		}
		//sorting in ascending order (default)
		Collections.sort(list);

		//sorting in descending order
		Collections.sort(list, Collections.reverseOrder());

		//searching
		boolean isExisted = list.contains("Microsoft");

	}
```

## Python
* List represents Array in Python. Unlike C/C++/Java, declare List in Python using `[ ]` instead of `{ }`.
* Python support many useful built-in functions to work with List: `len()`, `sort()`, `append()`, `insert()`, `pop()`, `del()`.
* Items in List could be in different types
* List is mutable (i.e., items could be changed in-place)
* Every collection type could be converted to list
* List comprehension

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
>>> A.index(2) #return the index of an item in the list
1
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
### List comprehension
Comprehension is the shortcut that build a sequence from another sequence with one line of code

A list comprehension includes (from left to right):
* An output expression
* An loop expression
* An condition (optional)

```
L = [1, 'a', 3, 'b', 5, 'd']
squared_list = [ val**2 for val in L if isinstance(val, int) ]
```
In above example:
* Output expression: `val**2`. The output expression could be a function call or a lambda
* Loop expression: `for val in L`
* Condition: `if isinstance(val, in)`

***set comprehension*** and ***dictionary comprehension*** are constructed with similar way but using `{ }` instead of `[ ]`

### Python Tuple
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
### Counting a pattern in list
Using `count()`
```python
lst.count(search_term)
```
Finding a word in a sentence that has the largest number of character appear.
```python
sentence = input("Type anything")
words = sentence.split(' ') 
max_word_count = 0 
 max_word = ""
 for word in words:
     max_char_count = 0 
 
     for char in word:
         count = word.count(char)
         if (max_char_count < count):
             max_char_count = count
     #we have max_char_count for the most frequency letter in this word
     if max_word_count < max_char_count:
         max_word_count = max_char_count
         max_word = word
 
 print(max_word)

```
### Tree Travel

Sample Input:
```
    1
      \
       2
        \
         5
        /  \
       3    6
        \
         4  
```
Sample output:
```
In-order: 1 2 3 4 5 6
Pre-order: 1 2 5 3 4 6 
Post-order: 4 3 6 5 2 1
```

***In-order***
```python
"""
Node is defined as
self.left (the left child of the node)
self.right (the right child of the node)
self.info (the value of the node)
"""
def inOrder(root):
    visited_lst = []
    stack = [root]
    while len(stack) > 0:
        node = stack.pop()
        if node.right is not None and node.right not in stack:
            stack.append(node.right)
            
        if node.left is not None and node.left not in visited_lst:
            stack.append(node)
            stack.append(node.left)
        else:
            visited_lst.append(node)
    
    for node in visited_lst:
        print(node.info, end=" ")
```
***Pre-order***


```python
def preOrder(root):
    stack = [root]
    while len(stack) > 0:
        node = stack.pop()
        
        print(node.info, end = " ")
        
        if node.right is not None:
            stack.append(node.right)
        if node.left is not None:
            stack.append(node.left)
```
***Post-order***
```python
def postOrder(root):
    visit_lst = []
    stack = [root]
    while len(stack) > 0:
        node = stack.pop()
        visit_lst.insert(0, node)
        # put right node first, then left node
        if node.left is not None:
            stack.append(node.left)
        if node.right is not None:
            stack.append(node.right)
    for node in visit_lst:
        print(node.info, end = " ")
```
***Height of binary tree:***

```
def height(root):
    h = 0
    queue = [root]
    root.level = 0
    while len(queue) > 0:
        # get tail of queue
        node = queue.pop()
        # updates h
        if h < node.level:
            h = node.level
        # set level for node's children and put them into head of queue
        if node.left is not None:
            node.left.level = node.level + 1
            queue.insert(0, node.left)
        if node.right is not None:
            node.right.level = node.level + 1
            queue.insert(0, node.right)
    return h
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

### Create dictionary from list
Create a dictionary from a given list with keys:values are items in list and their frequency, respectively.
```python
nums = [2, 3, 2, 3, 1, 5, 5, 4]
#Using dictionary comprehension and count()
d = {x:nums.count(x) for x in nums}
```
Result:
```
{2: 2, 3: 2, 1: 1, 5: 2, 4: 1}
```

## Ruby
## Javascript

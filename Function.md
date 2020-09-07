# C/C++
# C#
# Java
# Python
### *argv and **kwargv
* Python uses `*argv` for a variable number of arguments.
* We could see `*argv` as a tuple

```python
def myFunct(*argv):  
    for arg in argv:  
        print (arg) 
    
myFunct('Hello', 'welcome', 'to', 'my house')  
```
Result:
```
Hello
welcome
to
my house
```
### **kwargs
* Python uses keyword arguments for a variable number of key:value input in the function
* Treated as a dictionary
```python
def myFunct(arg1, **kwargs):  
    for key, value in kwargs.items(): 
        print ("%s == %s" %(key, value)) 
 
myFunction("Hello", first ='Welcome', mid ='to', last='Texas')
```
Result
```
first == Welcome
mid == to
last == Texas
```
To illustrate **kwargs is treated as dictionary
```python
def myFunct2(key1, key2, key3):
    print("first:", key1)
    print("second: ", key2)
    print("last: ", key3)

 kwargs = {'key1': 'val1', 'key2': 'val2', 'key3': 'val3'}
 myFunct2(**kwargs)
```
Result:
```
first: val1
second:  val2
last:  val3
```
So when we call **kwargs, Python assigns values to keys in the dictionary and pass keys as parameters.
Note that the function must use exactly the same keys as the dictionary.
# Ruby
# Javascript
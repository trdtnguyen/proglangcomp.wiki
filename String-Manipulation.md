# C
# C++
# C#
# Java
# Python
* string in Python is immutable. You should create another instance to keep the return result while manipulating string.
### Input
```python
sentence = input()
```
### Length
```python
sentence = input()
l = len(sentence)
```
### Split
```python
sentence = input()
words = sentence.split(' ')
```
### Concat
```python
s1 = "abc"
s2 = "def"
s3 = s1 + s2 # "abcdef"
```
### Finding
```python
word = "Hello World"
>>> print word.count('l') # count how many times l is in the string
3
>>> print word.find("H") # find the word H in the string
0
>>> print word.index("World") # find the letters World in the string
6
```
### Replacing
```python
word = "Hello World"
>>> word.replace("Hello", "Goodbye")
'Goodbye World'
```
### Slicing
```python
word = "Hello World"

print word[0] #get one char of the word
print word[0:1] #get one char of the word (same as above)
print word[0:3] #get the first three char
print word[:3] #get the first three char
print word[-3:] #get the last three char
print word[3:] #get all but the three first char
print word[:-3] #get all but the three last character

word = "Hello World"

word[start:end] # items start through end-1
word[start:] # items start through the rest of the list
word[:end] # items from the beginning through end-1
word[:] # a copy of the whole list
```
### Upper/Lower
```python
>>> str = "hEllo wOrld!"
>>> str
'hEllo wOrld!'
>>> print (str.upper())
HELLO WORLD!
>>> print (str.lower())
hello world!
>>> print (str.title())
Hello World!
>>> print (str.capitalize())
Hello world!
>>> print (str.swapcase())
HeLLO WoRLD!
>>> 
```
### Reverse
In Python, while we easily revert a list with `[::-1]`, revert a string need some tricks.
```python
>>> str = "Hello World"
>>> rev_list = list(reversed(str)) #use reversed() to return a object then convert to list
>>> rev_str = ''.join(rev_list) #join elements in the list
>> rev_str
'dlroW olleH'
```
### Other data types to string
* Use str(variable) to convert literal data types (int, float, char) to string
* Use `''.join()` to joint elements in collection data types (List, Set, Tuple) to string
```python
intVal = 10
floatVal = 1.23
intStr = str(intVal) # '10'
floatStr = str(floatVal) #'1.23'

L1 = ["Hello", "World"]
L2 = ["Hello", 123, "World", 4.56]

str1 = ''.join(L1) # "HelloWorld"
str2 = ' '.join(L1) # "Hello World"
str3 = ' '.join(L2) # Error because join only works with str. We should convert int and float to str as the next command
str4 = ' '.join( map(str, L2) ) #Ok! 'Hello 123 World 4.56'
```
### Get ASCII code from char
```python
>>> ord('a')
97
>>> chr(97)
'a'
```
# Ruby
# Javascript
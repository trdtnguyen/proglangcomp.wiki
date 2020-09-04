# C
# C++
# C#
# Java
List of manipulation functions:

functions | description
---------------- | ------
length() | length of string
concat(String) | concat a string and return the concated result
char charAt(int index) |
String substring(int beginIndex, int endIndex) |Return the substring from `beginIndex` to `endIndex - 1`. If `endIndex` is absent, get to the end of string.
String[] split(String regex) | Searches for a match as specified by the string argument (which contains a regular expression) and splits this string into an array of strings accordingly. The optional integer argument specifies the maximum size of the returned array. Regular expressions are covered in the lesson titled "Regular Expressions."
String[] split(String regex, int limit) |
CharSequence subSequence(int beginIndex, int endIndex) | Returns a new character sequence constructed from beginIndex index up until endIndex - 1.
String trim() | Returns a copy of this string with leading and trailing white space removed.
String toLowerCase() |
String toUpperCase() |


### Get characters and substring by index
Use `charAt()` and `substring()`
```
String substring(int beginIndex, int endIndex)
```
Return the substring from `beginIndex` to `endIndex - 1`. If `endIndex` is absent, get to the end of string.

```java
String str = "Hello world!"; 
char aChar = str.charAt(2);
String substr = str.substring(1, 3);
```

### Searching

functions | description
---------------- | ------
int indexOf(int ch)| Returns the index of the first occurrence of the specified character.
int lastIndexOf(int ch) | Returns the index of the last occurrence of the specified character.
int indexOf(int ch, int fromIndex) |
int lastIndexOf(int ch, int fromIndex)|
int indexOf(String str) | Returns the index of the ***first*** occurrence of the specified substring.
int lastIndexOf(String str) |  Returns the index of the ***last*** occurrence of the specified substring.
int indexOf(String str, int fromIndex) |
int lastIndexOf(String str, int fromIndex) |
boolean contains(CharSequence s) |Returns true if the string contains the specified character sequence.

### Replacing Characters and Substrings into a String

functions | description
---------------- | ------
String replace(char oldChar, char newChar) | Returns a new string resulting from replacing all occurrences of oldChar in this string with newChar.
String replace(CharSequence target, CharSequence replacement)	| Replaces each substring of this string that matches the literal target sequence with the specified literal replacement sequence.
String replaceAll(String regex, String replacement) | Replaces each substring of this string that matches the given regular expression with the given replacement.
String replaceFirst(String regex, String replacement) | Replaces the first substring of this string that matches the given regular expression with the given replacement.

### Reverse String 
Use for loop
```java
import java.util.Scanner;
 
public class ReverseString
{
 public static void main(String[] args)
 {
 System.out.println("Enter string to reverse:");
 
 Scanner read = new Scanner(System.in);
 String str = read.nextLine();
 String reverse = "";
 
 
 for(int i = str.length() - 1; i >= 0; i--)
 {
 reverse = reverse + str.charAt(i);
 }
 
 System.out.println("Reversed string is:");
 System.out.println(reverse);
 }
}
```

Use StringBuilder
```java
import java.util.Scanner;
 
public class ReverseString
{
 public static void main(String[] args)
 {
 System.out.println("Enter string to reverse:");
 
 Scanner read = new Scanner(System.in);
 String str = read.nextLine();
 
 StringBuilder sb = new StringBuilder(str);
 
 System.out.println("Reversed string is:");
 System.out.println(sb.reverse().toString());
 }
}
```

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
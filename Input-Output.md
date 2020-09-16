# stdin - stdout
## C
Use `scanf()` and `printf()` 

```c
#include <stdio.h>
 #include <stdlib.h>
 #include <string.h>
 
 #define MAX_LENGTH 1000
 int main(int argc, char** argv){
 
     FILE *fp = fopen(argv[1],"r");
     int numbers[MAX_LENGTH];
     int count = 0;
 
     while(!feof(fp) && count < MAX_LENGTH) {
         //read numbers from file
         int tem;
         fscanf(fp, "%d", &tem);
         numbers[count] = tem;
         count++;
      }   
 
      for (int i = 0; i < count; i++){
          for (int j = 0; j < count - i - 1; j++){
              if(numbers[j] > numbers[j+1]){
                  //swap two items
                  int temp = numbers[j];
                  numbers[j] = numbers[j+1];
                  numbers[j+1] = temp;
              }   
          }   
      }   
      printf("%d", numbers[0]);
      for (int i = 1; i < count; i++){
          printf(" %d", numbers[i]);                                                                                                                                                                              
      }   
     return 0;
 }
```
## C++
Use `cin` and `cout` for getting value and putting value from stdin and to stdout, respectively.

Require: `iostream.h`
```c
#include <iostream>

using namespace std;

int main (int argc, char** argv) {
  string myString;
  int myInt;
  cin >> myInt;
  //use getline() for string because cin >> only get non-space value
  getline(cin, myString);
  
  cout << "myInt is " << myInt << endl;
  cout << "myString is " << myString << endl;
}
```
## C#
## Java
For getting value from `stdin`, use `Scanner` class in `java.until`.

For output to stdout, use `System.out`

```java
import java.util.*;

public static void main(String[] args){
  try {
     //suppose the input1.txt locates at the same directory with the main.java
     File file = new File("src\\test\\input1.txt");
     Scanner sc = new Scanner(file);
     //better version
     Scanner sc= new Scanner(new FileInputStream("src\\input1.txt"));
     String str;	
     while (sc.hasNextLine()){
         str= sc.nextLine();
         //handle str
     }
     sc.close();
      } catch (Exception e) {
	  System.out.println("ERROR - cannot open front.in ");
      }
}
```

## Python
### stdin
* `raw_input()` receive a line string from stdin
* `input()` receive a line string from stdin and treat that as a Python statement.
```python
str1 = raw_input("Enter your input: ")
print "Received input from raw_input() is : ", str1

str2 = input("Enter your input: ")
print "Received input from input() is : ", str2
```

Result:
```
Enter your input: 1+2
Received input from raw_input() is :  Hello Python
```

### stdout
* print() make a new line at the end as default. To make a new line in the middle of the text, use `\n`.
```pytnon
print('a')
print('b \n c')
```
Result
```
a
b 
c
```
* Using string modulo (%)
```python
>>> print ("int value: %2d, float value: %5.2f" %(123, 123.456))
int value: 123, float value: 123.46
```
* Using string.format()
```python
int_val = 123
float_val = 123.456
s_val = 'string_test'
print('val1 is: {} val2 is: {}'.format(int_val, s_val))
print('val1 is: {0} val2 is: {1}'.format(int_val, s_val))
print('val1 is: {1} val2 is: {0}'.format(int_val, s_val))
```
Result
```
val1 is: 123 val2 is: string_test
val1 is: 123 val2 is: string_test
val1 is: string_test val2 is: 123
```
* Align string
```python
s_val = 'string_test'
print(s_val.center(40,'#'))

```
## Ruby
## Javascript

# File IO
## C
## C++
Use `ifstream` object and `ofstream` object for input and output, respectively.

The general process is:
* Open file using `open()`
* Get line from file: using either `getline(ifstream, string)` or `ifstream.getline(str, MAX_CHAR)`
* Do the work
* Write to file using `<<`
* Close streams using `ifstream.close()` and `ofstream.close()`

```c
#include <iostream>
#include <fstream>
#include <string>
 
using namespace std;
 
int main(int argc, char** argv) {
     if(argc != 2) {
         cout << "Wrong parameter. Usage: LCS inputfile" << endl;
         return -1; 
     }   
 
     ifstream ifs;
     ifs.open(argv[1]);
 
     if(!ifs) {
         cout << "Cannot open input file" << endl;
         return -1; 
     }   
 
     string strA, strB;
 
     getline(ifs, strA);
     getline(ifs, strB);
 
     if(strA.length() > 20 || strB.length() > 20){
         cout << "input strings too long, the input string must least than 20 characters" << endl;
         ifs.close();                                                                                                                                                                                             
         return -1; 
     }   
 
     int max = 0;
     int i = 0;
     while (i < strB.length()){
 
     }   
 
     ifs.close();
     return 0;
 }
```

## C#
## Java
## Python
Attributes | Description
---- | ----
r | (Default) open for reading only. Point to the beginning of the file
Using `readlines()`
```python
file1 = open('myfile.txt', 'r') 
Lines = file1.readlines() 
  
count = 0
# Strips the newline character 
for line in Lines: 
print("Line{}: {}".format(count, line.strip())) 
```

Using `readline()`
```python
file1 = open('myfile.txt', 'r') 
count = 0
  
while True: 
    count += 1
  
    # Get next line from file 
    line = file1.readline() 
  
    # if line is empty 
    # end of file is reached 
    if not line: 
        break
    print("Line{}: {}".format(count, line.strip())) 
  
file1.close() 
```

Use for loop
```python
# Opening file 
file1 = open('myfile.txt', 'r') 
count = 0
  
# Using for loop 
print("Using for loop") 
for line in file1: 
    count += 1
    print("Line{}: {}".format(count, line.strip())) 
  
```
Write to file
```python
L = ["Hello\n", "how\n", "are\n", "you?\n"] 
  
# Writing to a file 
file1 = open('myfile.txt', 'w') 
file1.writelines((L)) 
file1.close() 
```
## Ruby
## Javascript
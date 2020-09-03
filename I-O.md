# stdin - stdout
## C
Use `scanf()` and `printf()` 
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
  Scanner scanner = new Scanner(System.in);
  String myString = scanner.next();
  int myInt = scanner.nextInt();
  scanner.close();

  System.out.println("myString is: " + myString);
  System.out.println("myInt is: " + myInt);
}
```

## Python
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
## Ruby
## Javascript
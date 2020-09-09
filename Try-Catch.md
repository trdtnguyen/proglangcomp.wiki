# C++
# C#
# Java
# Python
* List of [exceptions](https://docs.python.org/3/library/exceptions.html).
* The basic try/except handling
```python
try:
   # Try running some code
except ExceptionName1:
   # Run this code if ExceptionName1 happens
except ExceptionName2:
   # Run this code if ExceptionName2 happens
...
finally:    # <--- optional
   # Run this code no matter what
```
* Standard exceptions are inherited from `BaseException` or `Exception`
```
BaseException
+-- Exception
    +-- ArithmeticError
    |   +-- FloattingPointError
    |   +-- OverflowError    
    |   +-- ZeroDivisionError
    +-- TypeError
    +-- ValueError
    |   +-- UnicodeError
    |        +-- UnicodeDecodeError
    |        +-- UnicodeEncodeError
    |        +-- UnicodeTranslateError
    +-- RuntimeError
    ...
+-- SystemExit
```
* To define custome exceptions, inherit `BaseException` or one of its subclass
```python
class BalanceError(Exception): pass #empty class

class Customer:
  def __init__(self, name, balance):
     if(balance < 0):
         raise BalanceError("Balance has to be non-negative")
     else:
         self.name, self.balance = name, balance
```
* Use `raise ExceptionName('Error message here')` to throw the exception manually


# Javascript
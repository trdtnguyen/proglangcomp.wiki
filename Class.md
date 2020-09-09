# C++
# Java
# Python
* An instance attribute is created when it is first assigned a value. Named with all lowercase (e.g., `score`)
* An instance method has at least one parameter i.e., self. Named with all lowercase and underscore (e.g., `get_score()`).
* We can name `self` to any name we want but it is not recommended
* Class attribute = global variable. Declare and assign Class attributes inside the class body without using `self.`
* Class method = global method. Define Class method without self parameter. Class method must not modify instance attributes (those with self.).

Empty class
```python
#Empty class
class Empty:
   pass
```

Normal class with a constructor (__init__), instance attribute `name` and `score`, instance method `get_score`
```python
class Player:
  MAX_SCORE = 100 #Class attribute
  def __init__(self, name, score=0):
     self.name = name #this assignment declare a attribute and assign value for it
     self.score = score
  def get_score(self): #python class method has at least one self parameter
     return self.score

p = Player('Peter', 12)
score = p.get_score()
print(score) # 12
print(Player.MAX_SCORE) #100
```
* class method requires `@classmethod` keyword at the beginning and receive a special `cls` parameter as the first parameter.

```python
class BetterDate:    
    # Constructor
    def __init__(self, year, month, day):
      # Recall that Python allows multiple variable assignments in one line
      self.year, self.month, self.day = year, month, day
    
    # Define a class method from_str
    @classmethod
    def from_str(cls, datestr):
        # Split the string at "-" and convert each part to integer
        parts = datestr.split("-")
        year, month, day = int(parts[0]), int(parts[1]), int(parts[2])
        # Return the class instance
        return cls(year, month, day)
        
bd = BetterDate.from_str('2020-04-30')   
print(bd.year)
print(bd.month)
print(bd.day)
```
# Ruby
# Javascript
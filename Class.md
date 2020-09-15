# C++
# Java
# Python
* An instance attribute is created when it is first assigned a value. Named with all lowercase (e.g., `score`)
* An instance method has at least one parameter i.e., self. Named with all lowercase and underscore (e.g., `get_score()`).
* We can name `self` to any name we want but it is not recommended
* ***Instance attribute:*** 
   * Attribute of an instance. 
   * Different instances have different attributes even though the attributes have the same name.
* ***Instance method***: 
   * Always has `self` as the first parameter. 
   * Can modify both instance attributes and class attributes.
* ***Class attribute*** 
   * Global variables. 
   * Declare and assign Class attributes inside the class body without using `self.` 
   * Each instance has its own copy of Class attribute.
* ***Class method*** 
   * global method
   * Define Class method without self parameter. 
   * Class method must not modify instance attributes (those with self.).
   * Have `@classmethod` mark at the beginning of the function
   * Always has `cls` as the first parameter.
* ***Static method***
   * Start with `@staticmethod`
   * Can't modify both instance attributes and class attributes
   * No parameter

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
## Example
```python
class Pizza:
  def __init__(self, radius, ingredients):
     self.ingredients = ingredients
     self.radius = radius

  def __repr__(self):
      return f'Pizza({self.ingredients})'

  @classmethod
  def margherita(cls):
      return cls(['cheese', 'tomatoes'])
  
  @classmethod
  def prosciutto(cls):
      return cls(['cheese', 'tomatoes', 'ham', 'mushrooms'])
  
  def area(self):
     return self._cricle_are(self.radius)
  @staticmethod
  def _circle_area(r):
     return r ** 2 * math.pi
```
### Inheritance
```python
class BankAccount:
  def __init__(self, balance):
     self.balance = balance

  def withdraw(self, amount):
     self.balance = self.balance - amount

class SavingAccount(BankAccount):
   pass #empty class

saving_acct = SavingAccount(1000)
type(saving_acct) # __main__.SavingAccount
print(saving_acct.balance) #1000

isinstance(saving_acct, SavingAccount) # True
isinstance(saving_acct, BankAccount) # True

acct = BankAccount(1000)
isinstance(acct, SavingAccount) # False
isinstance(acct, BankAccount) # True
```
We could call the parent's method when implementing child class

```python
class Employee:
    def __init__(self, name, salary=30000):
        self.name = name
        self.salary = salary

    def give_raise(self, amount):
        self.salary += amount

        
class Manager(Employee):
    def display(self):
        print("Manager ", self.name)

    def __init__(self, name, salary=50000, project=None):
        Employee.__init__(self, name, salary)
        self.project = project

    # Add a give_raise method
    def give_raise(self, amount, bonus=1.05):
        Employee.give_raise(self, amount*bonus)
        
    
    
mngr = Manager("Ashta Dunbar", 78500)
mngr.give_raise(1000)
print(mngr.salary)
mngr.give_raise(2000, 1.03)
print(mngr.salary)
```

## Operator overloading
Operator | Method
----- | -----
`==`  | `__eq__()`
`!=`  | `__ne__()`
`>=`  | `__ge__()`
`<=`  | `__le__()`
`>`  | `__gt__()`
`<`  | `__lt__()`

When both the parent and the children implement the same `__eq__` operator, using that operator on child class and parent class will call child's operator
```python
class Parent:
    def __eq__(self, other):
        print("Parent's __eq__() called")
        return True

class Child(Parent):
    def __eq__(self, other):
        print("Child's __eq__() called")
        return True

p = Parent()
c = Child()

p == c 
```
## String Representation
* `__str__`: ***str***ing representation informal, for end user
* `__repr__`: ***repr***oducible ***repr**esentation. Formal, for developer. Fallback for print. Recomended.
Method  | Usage
----- | -----
`__str__()` | `print(obj)`, `str(obj)`
`__repr__()` | `repr(np.array([1,2,3])`, `np.array([1,2,3])`

```python
class Customer:
  def __init__(self, name, balance):
     self.name, self.balance = name, balance

cust = Customer("Peter", 3000)
print(cust) # print memory address of the object
```

```python
class Customer:
  def __init__(self, name, balance):
     self.name, self.balance = name, balance

  def __str__(self):
    cust_str = """
    Customer: 
       name: {name}
       balance: {balance}
    """.format(name = self.name, \
               balance = self.balance)
    return cust_str
   
   def __repr__(self):
      return "Customer('{name}', {balance})".format(name = self.name, balance = selft.balance)

cust = Customer("Peter", 3000)
str(cust) # call __str__()
print(cust) # call __str__()
cust # call __repr__
```
## Polymorphism
***Liskov substitution principle (LSP)***: Baseclass should be interchangeable with any of its subclasses without altering any properties of the program.

* Syntactically: function signatures are compatible: arguments, returned values
* Semantically: the state of the object and the program remains consistent 
  * subclass method doesn't strengthen input conditions
  * subclass method doesn't weaken output conditions
  * no additional exceptions
* ***The ultimate rule:*** No LSP - No Inheritance

***Violating LSP examples:***
* Syntactic incompatibility:
   * `BankAccount.withdraw()` requires 1 parameter but `CheckingAccount.withdraw()` requires 2. (But it's ok if the subclass has default value for the second parameter)
* Subclass strengthening input conditions
   * `BankAccount.withdraw()` accepts any amount, but `CheckingAccount.withdraw()` assumes that the amount is limited.
* Subclass weakening output conditions
   * `BankAccount.withdraw()` can only return positive balance or cause an error, but `CheckingAccount.withdraw()` can return negative balance.

* Changing additional attributes in subclass's method
* Throwing additional exceptions in the subclass's method.
## Private attribute, private function
* Use one underscore before method name to prevent that function is inherited
* Use double underscore before attribute name to prevent that attribute is inherited
* Use `@property` on a method whose name is exactly the name of the restricted attribute; return the internal attribute

property | usage
--------- | --------
`@property` | use for the method that is called when the property's value is retrieved
`@<attribute>.getter` | Use to set a new value for the internal attribute
`@<attribute>.setter` | Use to set a new value for the internal attribute
`@<attribute>.deleter` | Use for the method that is called when the property's is deleted using `del`

```python
class Employer:
   def __init__(self, name, salary):
      self._name, self._salary = name, salary

  @property
  def salary(self):
     return self._salary

  @salary.setter
  def salary(self, new_salary):
     if new_salary < 0:
        raise ValueError("Invalid Salary")
     self.salary = new_salary

emp = Employee("Peter", 35000)
# accessing the property
emp.salary #call getter 35000
emp.salary = 80000 # call setter
```

# Ruby
# Javascript
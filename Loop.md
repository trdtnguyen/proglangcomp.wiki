# C/C++
Support `for(;;)`, `while()`, `do {..} while()`
Support: `break`, `continue`
```c
for (int i = 0; i < n ; ++i){
  ...
  if (condition)
    break;
}

while (i < n){
   ...
   if (condition)
      break;

   i++;
}
```
# C#
# Java
Similar to C/C++, Java uses `for(;;)` and `while(condition)` loop.

Similar to C++, Java uses `for (val : arr)` style.
Support: `break`, `continue`

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
for (String i : cars) {
  System.out.println(i);
}
```
# Python
Support: `break`, `continue`
```python
A = [1, 2, 3, 5]

for i in A:
  print(A[i])
```

Looping with dictionary
```python
dict = {"key1":"val1", "key2":"val2", "key3":"val3"}
for k, v in dict.items():
   print(k, v)
```

# Ruby
```ruby
while($_ != "q")
   puts "Running..."
   print "Enter q to quit: "
   gets chomp
end

for value in 1..10
   puts "This is iteration " + value.to_s
end

print "Your pizza comes with "
for item in [“pepperoni”, “sausage”, “olives”]
   print item + " "
end
```
# Javascript
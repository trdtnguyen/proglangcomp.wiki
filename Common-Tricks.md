## GCD (Greatest Common Divisor) and LCM (Least Common Multiple)
```
import math
from functools import reduce

def compute_gcd(a, b):
    while(b):
        a, b = b, a % b
    return a
def compute_lcm(a, b):
    # a * b = gcd * lcm
    return (a * b)// compute_gcd(a, b)

l = [4, 6, 12]
g = reduce(compute_gcd, l)
l = reduce(compute_lcm, l)
print(g)
print(l)
```

## Check n is power of 2
```
def isPowerOf2(n):
   return ( (n & (n - 1)) == 0)
```
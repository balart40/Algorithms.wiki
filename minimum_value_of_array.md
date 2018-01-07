# Welcome to the "Finding the minimum value of an array" wiki

```python
import math
import random

def min(array):
    min=float("Inf")
    # for loop which will go through n values of array
    for i in range(len(array)):
        if array[i]<=min:
            min= array[i]
    return min

A = [random.randint(-11,11) for r in xrange(10)]

print "The min for the array: \n"
print A
print "\nUsing the min alfgorithm is: "
print min(A)
```
<br />

You can test the code in the platform provided by the Rice university at:
* http://www.codeskulptor.org
    * Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_13W8M1B4omSPwnk.py
    * Code at the Github Repo
    * [Here]
(https://github.com/balart40/General_Classic_Algorithms/blob/master/python/minimum_value_of_array.py)
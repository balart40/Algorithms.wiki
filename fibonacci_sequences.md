# Welcome to the Python Implementation of Fibonacci sequences!

* **Site Map**
    * Definition
    * [First Implementation](#first-implementation-of-fibonacci)
        * Generating all the fibonacci sequence up to the n<sup>th</sup> element
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />

## first implementation of fibonacci
* Generating all the fibonacci sequence up to the n<sup>th</sup> element

```python
def fib(n):
    # Initialize array to None
    array = [None]*(n+1)
    print array
    array[0] = 1
    array[1] = 1
    # Generate all fibonacci numbers until the nth
    for i in range(2,n+1):
        array[i]=array[i-1]+array[i-2]
    print array
    # return nth value
    number = array[n]
    return number
    
n=10
print "The "+str(n)+"th number of the fibonacci sequence is"
print fib(n)
```
<br />
You can test the code in the platform provided by the Rice university at:
* http://www.codeskulptor.org
    * Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_cvEa22xfvoff6It.py
    * Code at the Github Repo
    * [Here](https://github.com/balart40/General_Classic_Algorithms/blob/master/python/fibonacci_seq_order_n_v1.py)
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
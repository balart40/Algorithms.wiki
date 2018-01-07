# Welcome to the Python Implementation of Fibonacci sequences!

<br />

* **Site Map**
    * Definition
    * [First Implementation](#first-implementation-of-fibonacci)
        * Generating all the fibonacci sequence up to the n<sup>th</sup> element
    * [Second Implementation](#second-implementation-recursive-fibonacci-function)
        * Recursive fibonacci function
    * [Third Implementation](#third-implementation-recursive-fibonacci-function-with-cache)
    * [Fourth Implementation](#fourth-implementation-generating-all-fib-sequence-numbers-without-saving-each-one-in-array-memory-efficient)
        * Generates all fibonacci sequence nnumbers up to the n<sup>th</sup> element but does not saves them on array, memory efficient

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

<br />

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
* If you follow the the code lines, the function basically performs the following
    * Since we are going to generate all the fibonacci sequence up to the n<sup>th</sup> number we need to create an array of size **n**
    * Then we initialize the first and second array cells to 1 since we know those
    * For the code:
```python
array[0]=array[1]=1
```
* We will consider the aforementioned an operation and/or iteration therefore we will assign to this the operation constant C<sub>1</sub>
    * Then we have the for array loop which iterate ¡s from i=2 to n-1 with the operation:
```python 
array[i]=array[i-1]+array[i-2]
```
* For which we will add the operation Constant C<sub>2</sub>
    * If you observe the for loop calculate each fibonacci number up to the n-1
    * We assign to the variable number the value of the last calculated fibonacci sequence
```python 
number=array[n-1]
```
* For which we will assign the operation constant C<sub>3</sub>
    * Finally after all the fibonacci numbers have been calculated we provide the requested one with the line
```python 
return number
```
* For which we will assign the operation constant C<sub>4</sub>
    * Therefore to calculate the order or the algorithm we have the following expression
        * ![](http://mathurl.com/zck9hzd.png)
    * Then making a variable change 
    * k=n-1, n=2, then k=1, and we use another iterator (in this case j)
    * Also We group the Constants C<sub>1</sub>,C<sub>3</sub> and C<sub>4</sub> into C<sub>134</sub>
    * Leading in to the following expression
        * ![](http://mathurl.com/huugmm2.png)
    * The C<sub>5</sub> denotes the n=1 and n=2 constants
    * We rename the C<sub>134</sub> to C<sub>6</sub>
    * And since we know that the summation of a constant from j=1 to k is K then
        * ![](http://mathurl.com/j8ldo2k.png)
    * Developing the expression, re-substituting k=n-1, and grouping constant we obtain 
        * ![](http://mathurl.com/zrceq64.png)
    * We observe therefore that the order is lineal
    * Therefore
        * ![](http://mathurl.com/zgoadj7.png)
    * The order of this algorithm is linear

<br />

You can test the code in the platform provided by the Rice university at:

* http://www.codeskulptor.org
    * Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_cvEa22xfvoff6It.py
    * Code at the Github Repo
    * [Here](https://github.com/balart40/General_Classic_Algorithms/blob/master/python/fibonacci_seq_order_n_v1.py)
<br />
<br />

## second implementation recursive fibonacci function
* Generating all the fibonacci sequence up to the n<sup>th</sup> element
<br />

```python
# Algorithm that finds the nth number of 
# the fibonacci sequence, recursive implementation

def fib(n):
    if ((n==0) or (n==1)):
        return 1
    else:
        return fib(n-1)+fib(n-2)
    
n=8
print "The "+str(n)+"th number of the fibonacci sequence is"
print fib(n)

# The order of this algorithm is:
# E O (2^n)
# is 2^n, is exponentil
# Due to the Master´s theroem
# We have 2 branches (2 recursive calls)
# and n is the n th fibonacci number we seek
```
<br />

You can test the code in the platform provided by the Rice university at:
* http://www.codeskulptor.org
    * Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_wc2Lh46CpQ91xLI.py
    * Code at the Github Repo
    * [Here](https://github.com/balart40/General_Classic_Algorithms/blob/master/python/fibonacci_seq_order_2atn_recursvie_v2.py)
<br />
<br />
<br />

## third implementation recursive fibonacci function with cache
<br />

```python
# Algorithm that finds the nth number of 
# the fibonacci sequence, recursive implementation

def fib(k, cache):
    if ((k==0) or (k==1)):
        return 1
    elif(cache[k-1]!=0):
        return cache[k-1]+cache[k-2]
    else:
        cache[k-2]=fib(k-2, cache)
        cache[k-1]=fib(k-1, cache)
        cache[k]=cache[k-2]+cache[k-1]
        #print cache
    return cache[k]
    
n=8
cache = [0]*(n+1)
cache[0]=1
cache[1]=1
print "initial cache"
caches = [k for k in range(n+1)]
print caches        
print cache
print "The "+str(n)+"th number of the fibonacci sequence is"
print fib(n, cache)
# The order of this algorithm is:
# E O (n)
# is n, is Lineal
# Due to the cache we no longer repeat existing operations
```
<br />

You can test the code in the platform provided by the Rice university at:
* http://www.codeskulptor.org
    * Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_IQINe75rEoZ7wht.py
    * Code at the Github Repo
    * [Here](https://github.com/balart40/General_Classic_Algorithms/blob/master/python/fibonacci_seq_order_n_recursvie_w_cache_v3.py)

<br />

## fourth implementation generating all fib sequence numbers without saving each one in array memory efficient

```python
# Algorithm that finds the nth number of 
# the fibonacci sequence
def fib(n):
    # Jut define the first fibonacci numbers
    a=1
    b=1
    # Generate all fibonacci numbers until the nth
    for i in range(2,n+1):
        c=a+b
        b=a
        a=c
    # return nth value
    number = c
    return number
    
n=8
print "The "+str(n)+"th number of the fibonacci sequence is"
print fib(n)

# The order of this algorithm is:
# E O (n )
# is N (linear)
# Since the for loop goes through all the values
# of the array of length n
```
<br />

You can test the code in the platform provided by the Rice university at:
* http://www.codeskulptor.org
    ** Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_cZq3ktnE0Y6i5nW.py
    * Code at the Github Repo
    *  [Here](https://github.com/balart40/General_Classic_Algorithms/blob/master/python/fibonacci_seq_order_n_noArray_v4.py)
<script type="text/javascript"
  src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML">
</script>

<script type="text/x-mathjax-config">
MathJax.Hub.Config({
  tex2jax: {
    inlineMath: [['$','$'], ['\\(','\\)']],
    displayMath: [['$$','$$'], ['\[','\]']],
    processEscapes: true,
    processEnvironments: true,
    skipTags: ['script', 'noscript', 'style', 'textarea', 'pre'],
    TeX: { equationNumbers: { autoNumber: "AMS" }, extensions: ["AMSmath.js", "AMSsymbols.js"] }
  }
});
</script>

<script type="text/x-mathjax-config">
  MathJax.Hub.Queue(function() {
    // Fix <code> tags after MathJax finishes running. This is a
    // hack to overcome a shortcoming of Markdown. Discussion at
    // https://github.com/mojombo/jekyll/issues/199
    var all = MathJax.Hub.getAllJax(), i;
    for(i = 0; i < all.length; i += 1) {
        all[i].SourceElement().parentNode.className += ' has-jax';
    }
});
</script>

# Welcome to the Python Implementation of Fibonacci sequences!

`$ \sum_{i=1}^{10} t_i $`

$$ \sum_{i=1}^{10} t_i $$

`\( \sum_{i=1}^{10} t_i \)`

<div>$$ \sum_{i=1}^{10} t_i $$</div>

* **Site Map**
    * Definition
    * [First Implementation](#first-implementation-of-fibonacci)
        * Generating all the fibonacci sequence up to the n<sup>th</sup> element
    * [Second Implementation](#second-implementation-recursive-fibonacci-function)
        * Recursive fibonacci function
    * [Third Implementation](#third-implementation-recursive-fibonacci-function-with-cache)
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
So as you can see: 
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
    * [Here]
(https://github.com/balart40/General_Classic_Algorithms/blob/master/python/fibonacci_seq_order_n_recursvie_w_cache_v3.py)
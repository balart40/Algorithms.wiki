# Welcome to the Printer of two arrays wiki

* Site Map
    * [First implementation: Print two arrays content: Linear Order](#first-implementation-linear-order)
    * [Second implementation: Print sum of two arrays: Non Linear Order](#second-implementation-print-sum-of-two arrays)

<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>
<br \>

## first implementation linear order

```python
# Algorithm to print to arrays

def printer(arrayA, arrayB):
    for item in arrayA:
        print item
    print "\n"
    for item in arrayB:
        print item
        
arrayA = [1,2,3,4,5,6,7,8,9]

arrayB = [1,1,2,3,5,8,12,20,32,52,84]

printer(arrayA, arrayB)
```
<br />
You can test the code in the platform provided by the Rice university at:
* http://www.codeskulptor.org
    * Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_NGER4gVM5woK0IS.py
    * Code at the Github Repo
    * [Here]
(https://github.com/balart40/General_Classic_Algorithms/blob/master/python/printer_two_arrays_v1.py)
<br \>

## second implementation print sum of two arrays

```python
# algorithm to print sum of two to arrays

def printer(arrayA, arrayB):
    for itemA in arrayA:
        for itemB in arrayB:
            print (itemA+itemB)
        
arrayA = [1,2,3,4,5,6,7,8,9]

arrayB = [1,1,2,3,5,8,12,20,32,52,84]

printer(arrayA, arrayB)
```
<br />
You can test the code in the platform provided by the Rice university at:
* http://www.codeskulptor.org
    * Code at CodeSkulptor so you can test it
    * http://www.codeskulptor.org/#user41_xp2dEootJiAD6Om.py
    * Code at the Github Repo
    * [Here]
(https://github.com/balart40/General_Classic_Algorithms/blob/master/python/printer_sum_two_arrays.py)
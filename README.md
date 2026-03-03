# Python Lists


* A collection of items that can be **mutable**.
* Lists are built into the language so we do not have to load a library to use them.
* We create a list by putting values inside square brackets and separating the values with commas.


```python
odds = [1, 3, 5, 7]
```


```python
print(odds)
```

    [1, 3, 5, 7]


* Items in a list can be accessed by indices.
* These positions are numbered starting at 0, so the first element has an index of 0.


```python
fruits = ['apple', 'banana', 'kiwi', 'strawberry']
print(f"First fruit in the list is {fruits[0]}")
```

    First fruit in the list is apple


* Print more items in the list using indices.
* We can also use negative numbers as indices.


```python
print(f"Second fruit in the list is {fruits[1]}")
print(f"Last fruit in the list is {fruits[-1]}")
```

    Second fruit in the list is banana
    Last fruit in the list is strawberry


* New items can be added to a list by using the built-in _append_ function 


```python
fruits.append('mango')
print(fruits)
```

    ['apple', 'banana', 'kiwi', 'strawberry', 'mango']


* Items can be removed the list using _pop_ or _del_ functions.


```python
del(fruits[-1])
print(fruits)
```

    ['apple', 'banana', 'kiwi', 'strawberry']


* Updating an item in the list using indicies


```python
fruits[3]='blueberry'
print(fruits)
```

    ['apple', 'banana', 'kiwi', 'blueberry']


* A string is nothing but a list of characters in python.
* There is one important difference between lists and strings: we can change the values in a list, but we cannot change individual characters in a string. For example:


```python
name = "Sruthin"
```

* Strings are **immutable** in python.

## Exercise

### Create a list with ingredients in salsa and print them


```python
mild_salsa = ['peppers', 'onions', 'cilantro', 'tomatoes']
print('Ingredients in mild salsa:', mild_salsa)
print(f"Ingredients in mild salsa: {','.join(mild_salsa)}")
```

    Ingredients in mild salsa: ['peppers', 'onions', 'cilantro', 'tomatoes']
    Ingredients in mild salsa: peppers,onions,cilantro,tomatoes


## Nested Lists

* Since a list can contain any Python variables, it can even contain other lists.
* A nested list is a list with containg lists.


```python
grocery_list = [['apples', 'bananas', 'oranges'], ['chips', 'chocolates'], ['paper towels', 'soap']]
print(grocery_list[0])
print(grocery_list[0][1])
```

    ['apples', 'bananas', 'oranges']
    bananas


### Sorting Lists


```python
num_list = [55, 87, 23, 42, 2, 10, 15]
num_list.sort()
print(num_list)
num_list.sort(reverse=True)
print(num_list)
new_list = sorted(num_list, reverse=True)
print(new_list)
```

    [2, 10, 15, 23, 42, 55, 87]
    [87, 55, 42, 23, 15, 10, 2]
    [87, 55, 42, 23, 15, 10, 2]


### Unpacking Lists


```python
num_list = [55, 87, 23, 42, 2, 10, 15]
print(num_list)
print(*num_list)
```

    [55, 87, 23, 42, 2, 10, 15]
    55 87 23 42 2 10 15


## Heterogeneous Lists

* Lists in Python can contain elements of different types. Example:


```python
sample_ages = [10, 12.5, 'Unknown']
print(sample_ages)
```

    [10, 12.5, 'Unknown']



```python
odds = [1, 3, 5, 7, 9]
print(odds)
odds.append(11)
print(odds)
removed_element = odds.pop(1)
print(odds)
print(removed_element)
```

    [1, 3, 5, 7, 9]
    [1, 3, 5, 7, 9, 11]
    [1, 5, 7, 9, 11]
    3


* Use the _reverse_ function to reverse all the items in a list.


```python
odds.reverse()
print(odds)
```

    [1, 3, 5, 7, 9]


* In the example the list is modified in-place
* Also, Python stores a list in memory, and then can use multiple names to refer to the same list


```python
odds = [3, 5, 7]
primes = odds
primes.append(2)
print('primes:', primes)
print('odds:', odds)
```

    primes: [1, 3, 5, 7, 2]
    odds: [1, 3, 5, 7, 2]


* We can  use the list function, so we do not modify a list we did not mean to.


```python
odds = [3, 5, 7]
primes = list(odds)
primes.append(2)
print('primes:', primes)
print('odds:', odds)
```

    primes: [3, 5, 7, 2]
    odds: [3, 5, 7]


## Subsets in Lists

* Subsets of lists and strings can be accessed by specifying ranges of values in brackets.
* Similar to how we accessed ranges of positions in a NumPy array. This is commonly referred to as “slicing” the list/string.


```python
fruits = ['apple', 'banana', 'kiwi', 'strawberry', 'blueberry', 'raspberry', 'orange']
print(fruits)
print(fruits[0:4])
print(fruits[:4])
print(fruits[:-1])
print(fruits[-3:-1])
```

    ['apple', 'banana', 'kiwi', 'strawberry', 'blueberry', 'raspberry', 'orange']
    ['apple', 'banana', 'kiwi', 'strawberry']
    ['apple', 'banana', 'kiwi', 'strawberry']
    ['apple', 'banana', 'kiwi', 'strawberry', 'blueberry', 'raspberry']
    ['blueberry', 'raspberry']


## Exercise

* Create a list with all the months in a year.
* Then print all the months that when school is in session for the fall semester (September, October, November, December)


```python
months = ['jan', 'feb', 'mar', 'apr', 'may', 'jun', 'jul', 'aug', 'sep', 'oct', 'nov', 'dec']
print(months[8:12])
print(months[8:])
print(months[-4:])
```

    ['sep', 'oct', 'nov', 'dec']
    ['sep', 'oct', 'nov', 'dec']
    ['sep', 'oct', 'nov', 'dec']


# Repeating Actions with Loops

* How can I do the same operations on many different values over and over again?
* This can be achieved with a **for loop**


```python
odds = [1, 3, 5, 7]
print(odds[0])
print(odds[1])
print(odds[2])
print(odds[3])

```

    1
    3
    5
    7


This is a bad approach for three reasons:

* Not scalable. Imagine you need to print a list that has hundreds of elements. It might be easier to type them in manually.

* Difficult to maintain. If we want to decorate each printed element with an asterisk or any other character, we would have to change four lines of code. While this might not be a problem for small lists, it would definitely be a problem for longer ones.

* Fragile. If we use it with a list that has more elements than what we initially envisioned, it will only display part of the list’s elements. A shorter list, on the other hand, will cause an error because it will be trying to display elements of the list that do not exist.


```python
# Modify the list
# odds.append(9)
# odds.pop(1)

# Modify the print statements using f strings
for num in odds:
    print(num)
len(odds)

for i, num in enumerate(odds):
    print(f"index:{i} Value:{num}")
```

    1
    3
    5
    7
    index:0 Value:1
    index:1 Value:3
    index:2 Value:5
    index:3 Value:7


* The syntax for a for loop is `for variable in collection:`

* Variable names in a for loop must be unique. When they clash with other variables there might be un-intended effects


```python
name = 'Rosalind'
list_of_names = ['Curie', 'Darwin', 'Turing']
#for name in ['Curie', 'Darwin', 'Turing']:
for name in list_of_names:
    print(name)
print('after the loop, name is', name)
```

    Curie
    Darwin
    Turing
    after the loop, name is Turing


* Use the _len_ function to get the length of a list


```python
print(f"Total number of names in the list is {len(list_of_names)}")
```

    Total number of names in the list is 3


## Exercises

Python has a built-in function called `range` that generates a sequence of numbers. range can accept 1, 2, or 3 parameters.

* If one parameter is given, range generates a sequence of that length, starting at zero and incrementing by 1. For example, `range(3)` produces the numbers 0, 1, 2.
* If two parameters are given, range starts at the first and ends just before the second, incrementing by one. For example, `range(2, 5)` produces 2, 3, 4.
* If range is given 3 parameters, it starts at the first one, ends just before the second one, and increments by the third one. For example, `range(3, 10, 2)` produces 3, 5, 7, 9.
Using range, write a loop that prints the first 3 natural numbers:


```python
for num in range(1,4):
    print(num)
```

    1
    2
    3


* Print each character in the word `oxygen`. Hint: A string is nothing but a list of characters


```python
word = "oxygen"
for char in word:
    print(char)
```

    o
    x
    y
    g
    e
    n


* Write a loop that calculates the sum of first 5 numbers. Hint: use `range` function.


```python
result = 0
for i in range(1,6):
    result = result + i
print(f"Sum of first 5 numbers is: {result}")
```

    Sum of first 5 numbers is: 15


# Conditionals

* Python to take different actions, depending on a condition, with an `if` statement:


```python
num = 37
if num > 100:
    print('greater')
else:
    print('not greater')
print('done')
```

    not greater
    done


The second line of this code uses the keyword if to tell Python that we want to make a choice. If the test that follows the if statement is true, the body of the if (i.e., the set of lines indented underneath it) is executed, and “greater” is printed. If the test is false, the body of the else is executed instead, and “not greater” is printed. Only one or the other is ever executed before continuing on with program execution to print “done”:

Conditional statements don’t have to include an else. If there isn’t one, Python simply does nothing if the test is false:


```python
num = 53
print('before conditional...')
if num > 100:
    print(num, 'is greater than 100')
print('...after conditional')
```

    before conditional...
    ...after conditional


We can also chain several tests together using elif, which is short for “else if”. 


```python
num = -3

if num > 0:
    print(f"{num} is positive")
elif num == 0:
    print(f"{num} is zero")
else:
    print(f"{num} is negative")
```

    -3 is negative


Along with the > and == operators we have already used for comparing values in our conditionals, there are a few more options to know about:

* `>: greater than`
* `<: less than`
* `==: equal to`
* `!=: does not equal`
* `>=: greater than or equal to`
* `<=: less than or equal to`

We can also combine tests using `and` and `or`. `and` is only true if both parts are true:


```python
if (1 > 0) and (-1 <= -2):
    print("Both parts are true")
else:
    print("at least one part is false")

# loop for or statement
if (1 > 0) or (-1 <= -2):
    print("at least one part is true")
else:
    print("Both parts are false")
```

    at least one part is false
    at least one part is true


## Exercises


```python
if 4 > 5:
    print('A')
elif 4 == 5:
    print('B')
elif 4 < 5:
    print('C')
```

    C


### What is truth

* True and False booleans are not the only values in Python that are true and false. In fact, any value can be used in an if or elif


```python
if 'word':
    print('word is true')
if 1:
    print('one is true')
if []:
    print('empty list is true')
```

    word is true
    one is true


* Use the `not` keyword to check if a condition is not true


```python
if not '':
    print('empty string is not true')
if not 'word':
    print('word is not true')
if not not True:
    print('not not True is true')
```

    empty string is not true
    not not True is true


### Conditionals on strings

* All strings have a built in function _startswith_ that can be used with if statement
* `String.startswith(str)`


```python
name = "Michigan State University"
if (name.startswith('Michigan')):
    print ("Located in Michigan")
else:
    print ("Not located in Michigan")
    
```

    Located in Michigan


### Sorting into buckets 

* We have list with several file names
* Sort the list of file names into 3 lists, with the same type of files together.


```python
filenames = ['large_file1.txt', 'large_file2.txt', 'large_file3.txt', 'other_file1.txt', 'other_file2.txt', 'small_file1.txt', 'small_file2.txt']
largefiles = []
smallfiles = []
otherfiles = []
```


```python
for name in filenames:
    if name.startswith('large'):
       largefiles.append(name)
    elif name.startswith('small'):
        smallfiles.append(name)
    elif name.startswith('other'):
        otherfiles.append(name)
    else:
        print(f"file {name} does not fall into any category")
print(largefiles)
print(smallfiles)
print(otherfiles)
```

    ['large_file1.txt', 'large_file2.txt', 'large_file3.txt']
    ['small_file1.txt', 'small_file2.txt']
    ['other_file1.txt', 'other_file2.txt']


## In-place operators

* Combining an arithmitic operators `+,-,*` with assignment operators `=`


```python
x = 3
#x = x+3
x += 3
#x *=3
print(x)
```

    6


* Write a loop that counts the number of vowels in a character string.
* Test it on a few individual words and full sentences.
* Once you are done, compare your solution to your neighbor’s. Did you make the same decisions about how to handle the letter ‘y’ (which some people think is a vowel, and some do not)?
* `vowels = 'aeiouAEIOU'` and `sentence = 'Mary had a little lamb.'`.
* Hint: use for loop to loop over the string, use if condition to check if the character is a vowel, and use inplace operator to count.


```python
vowels = 'aeiouAEIOU'
sentence = 'Mary had a little lamb.'

count = 0
for i in sentence:
    if i in vowels:
        count += 1
print(f"Total vowels in the sentence: {count}")
```

    Total vowels in the sentence: 6


# Errors and Exceptions

* Every programm encounters errors and understanding what they mean is crucial to fix them.
* Encountering errors and exceptions can be very frustrating at times, and can make coding feel like a hopeless endeavour.
* However, understanding what the different types of errors are and when you are likely to encounter them can help a lot.
* Once you know why you get certain types of errors, they become much easier to fix.
* Errors in Python have a very specific form, called a traceback. Let’s examine one:


```python
ice_creams = [
        'chocolate',
        'vanilla',
        'strawberry'
    ]
print(ice_creams[3])
```


    ---------------------------------------------------------------------------

    IndexError                                Traceback (most recent call last)

    Cell In[121], line 6
          1 ice_creams = [
          2         'chocolate',
          3         'vanilla',
          4         'strawberry'
          5     ]
    ----> 6 print(ice_creams[3])


    IndexError: list index out of range


* This particular error has only one level. The number of arrows indicate the number of levels.
* The last level is the actual place where the error occurred.

### Syntax errors


```python
ice_creams = [
        'chocolate',
        'vanilla',
        'strawberry'
    ]
for ice_cream in ice_creams
    print(ice_cream)
```


      Cell In[123], line 6
        for ice_cream in ice_creams
                                   ^
    SyntaxError: expected ':'



* Here, Python tells us that there is a SyntaxError on line 1, and even puts a little arrow in the place where there is an issue. 

### Indentation errors


```python
ice_creams = [
        'chocolate',
        'vanilla',
        'strawberry'
    ]
for ice_cream in ice_creams:
    print(f"Full list of icecreams: {ice_creams}")
     print(ice_cream)
```


      Cell In[125], line 8
        print(ice_cream)
        ^
    IndentationError: unexpected indent



* IndentationError is more specific: it always means that there is a problem with how your code is indented.
* Some indentation errors are harder to spot than others. In particular, mixing spaces and tabs can be difficult to spot because they are both whitespace.

### Variable Name Errors

* Another very common type of error is called a NameError, and occurs when you try to use a variable that does not exist. For example:


```python
print(a)
```


    ---------------------------------------------------------------------------

    NameError                                 Traceback (most recent call last)

    Cell In[127], line 1
    ----> 1 print(a)


    NameError: name 'a' is not defined



```python
num_count = 0
for number in range(10):
    num_count = num_count + number
print('The count is:', count)
```

    The count is: 51


* Finally, the third possibility is that you made a typo when you were writing your code. Let’s say we fixed the error above by adding the line Num_count = 0


### File errors

* The most common one is `FileNotFoundError`


```python
file = open("/Users/gaddamsr/Downloads/myfile.txt", 'r')
```


    ---------------------------------------------------------------------------

    FileNotFoundError                         Traceback (most recent call last)

    Cell In[133], line 1
    ----> 1 file = open("/Users/gaddamsr/Downloads/myfile.txt", 'r')


    File ~/miniforge3/envs/carpentries/lib/python3.14/site-packages/IPython/core/interactiveshell.py:344, in _modified_open(file, *args, **kwargs)
        337 if file in {0, 1, 2}:
        338     raise ValueError(
        339         f"IPython won't let you open fd={file} by default "
        340         "as it is likely to crash IPython. If you know what you are doing, "
        341         "you can use builtins' open."
        342     )
    --> 344 return io_open(file, *args, **kwargs)


    FileNotFoundError: [Errno 2] No such file or directory: '/Users/gaddamsr/Downloads/myfile.txt'


* You may also encounter `UnsupportedOperationError` when you don't have sufficient permissions to write to a file

# Functions in Python

* We have learned a lot about writing loops and if conditions in Python. Now we will learn about re-usable code called functions.
* In Python functions start with the keyword `def`


```python
def function_name(args):
    # function logic
    # return value if any
    pass
```


```python
fahrenheit_val = 99
celsius_val = ((fahrenheit_val - 32) * (5/9))
```

* Lets write a function to convert fahrenheit into celsius


```python
def fahrenheit_to_celcius(fahrenheit_val):
    # formula for conversion
    celsius_val = ((fahrenheit_val - 32) * (5/9))
    # return the result
    return celsius_val
```


```python
fahrenheit_to_celcius(99)
```




    37.22222222222222



* Write a function that converts celsius to kelvin
* Hint: the formula is celsius_val + 273.15


```python
def celsius_to_kelvin(temp_c):
    return temp_c + 273.15
```


```python
celsius_to_kelvin(37.22)
```




    310.37



* Write a function that converts fahrenheit to kelvin


```python
def fahrenheit_to_kelvin(fahrenheit_val):
    '''
    Converts fahrenheit to kelvin
    '''
    celsius_val = fahrenheit_to_celcius(fahrenheit_val)
    kelvin_val = celsius_to_kelvin(celsius_val)
    return kelvin_val
```


```python
help(fahrenheit_to_kelvin)
```

    Help on function fahrenheit_to_kelvin in module __main__:
    
    fahrenheit_to_kelvin(fahrenheit_val)
        Converts fahrenheit to kelvin
    



```python
fahrenheit_to_kelvin(99)
```




    310.3722222222222



### Variable scope

* In composing our temperature conversion functions, we created variables inside of those functions, such as `celsius_val`, `kelvin_val`, etc.
* These variables are not availabe outside of the function
  


```python
def fahrenheit_to_kelvin(fahrenheit_val):
    '''
    Converts fahrenheit to kelvin
    '''
    new_celsius_val = fahrenheit_to_celcius(fahrenheit_val)
    print(f"Celsius value: {new_celsius_val}")
    kelvin_val = celsius_to_kelvin(celsius_val)
    return kelvin_val
fahrenheit_to_kelvin(99)
print(f"Celsius value: {new_celsius_val}")
```

    Celsius value: 37.22222222222222



    ---------------------------------------------------------------------------

    NameError                                 Traceback (most recent call last)

    Cell In[169], line 10
          8     return kelvin_val
          9 fahrenheit_to_kelvin(99)
    ---> 10 print(f"Celsius value: {new_celsius_val}")


    NameError: name 'new_celsius_val' is not defined


### Documenting functions


```python
def fahrenheit_to_kelvin(fahrenheit_val):
    '''
    Converts fahrenheit to kelvin
    Args:
        fahrenheit_val (str): Temperature in fahrenheit
    return: kelvin_val (str): Temperature in Kelvin
    '''
    new_celsius_val = fahrenheit_to_celcius(fahrenheit_val)
    print(f"Celsius value: {new_celsius_val}")
    kelvin_val = celsius_to_kelvin(celsius_val)
    return kelvin_val
fahrenheit_to_kelvin(99)

```

    Celsius value: 37.22222222222222





    310.3722222222222




```python
help(fahrenheit_to_kelvin)
```

    Help on function fahrenheit_to_kelvin in module __main__:
    
    fahrenheit_to_kelvin(fahrenheit_val)
        Converts fahrenheit to kelvin
        Args:
            fahrenheit_val (str): Temperature in fahrenheit
        return: kelvin_val (str): Temperature in Kelvin
    



```python
fahrenheit_to_kelvin.__doc__
```




    '\nConverts fahrenheit to kelvin\nArgs:\n    fahrenheit_val (str): Temperature in fahrenheit\nreturn: kelvin_val (str): Temperature in Kelvin\n'



### Defining Defaults

* We saw how functions can accept arguments
* We can also set default values to the arguments


```python
def sum_of_numbers(a, b=5):
    return a + b
print(sum_of_numbers(3,4))
```

    7


## Exercise

### Return vs Print


```python
def add(a, b):
    print(a + b)
result = add(3, 4)
print(result)
```

    7
    None



```python
def add(a, b):
    return a + b
result = add(3, 4)
print(result)
```

    7


### Selecting characters from string
* Write a function called outer that returns a string made up of just the first and last characters of its input. A call to your function should look like this:
* `print(outer('helium'))` should return `hm`


```python
def outer(input_string):
    return input_string[0] + input_string[-1]
```


```python
print(outer('helium'))
```

    hm


### Args and Key word args


```python
def order_pizza(size, *toppings, **details):
    print(size)
    for topping in toppings:
        print(topping)
    for key, val in details.items():
        print(f"{key=} and {val=}")
order_pizza("Medium", "Pineapple", "Olives", "Chicken", {'instructions':'Leave it on the proch', 'tip': '$5'})
```

    Medium
    Pineapple
    Olives
    Chicken
    {'instructions': 'Leave it on the proch', 'tip': '$5'}



```python

```

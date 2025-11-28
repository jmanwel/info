# PYTHON

## The underscore (_) variable

The underscore (_) variable has several key uses:
1. Interpreter Placeholder: Stores the result of the last executed expression in the interpreter.
```<python>
5 + 3
8
_ * 2
16
```
2. Ignoring Values: Used to ignore values in assignments.
```<python>
a,_,c=(1,2,3)
```
3. Loop Iterations: Used in loops when the loop variable is not needed.
```<python>
for _ in range(5):
    print("Hello")
```
4. I18n Translation: Used as an alias for the gettext function.
```<python>
importgettext
_=gettext.gettext
```
5. **Single Leading Underscore _var**: Indicates a private variable or method.
6. **Single Trailing Underscore var_**: Avoids conflicts with Python keywords.
7. **Double Leading Underscore __var**: Triggers name mangling to avoid conflicts in subclasses.
8. **Double Leading and Trailing Underscore __var__**: Reserved for special use in the language (e.g., magic methods like __init__).

### Looping with enumerate()
Instead of manually managing loop counters, use enumerate() to get both the index and the item.
```<python>
fruits = ['apple', 'banana', 'cherry']
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")
```
### Looping in Reverse
Use reversed() to loop through a sequence in reverse order.
```<python>
for i in reversed(range(5)):
    print(i)
```
### Looping with Multiple Sequences
Use zip() to loop through multiple sequences in parallel.
```<python>
names = ['Alice', 'Bob', 'Charlie']
ages = [25, 30, 35]
for name, age in zip(names, ages):
    print(f"{name} is {age} years old")
```
### Comparison: if all(...) vs. if with Multiple and Conditions

When writing conditional statements in Python, there are often scenarios where you need to check multiple conditions. Two common approaches are:

Using if with multiple and operators.
Using if all(...) with a list or generator expression.
```<python>
condition1 = x > 0
condition2 = y < 10
condition3 = z == 5
if condition1 and condition2 and condition3:
    print("All conditions are met!")
```
### Using else with Loops
The else block is executed when the loop completes normally (i.e., without encountering a break statement):
```<python>
for i in range(5):
    print(i)
else:
    print("Loop completed")
```
This will print numbers 0 to 4 followed by “Loop completed”.

### List Comprehensions
List comprehensions provide a concise way to create lists:
```<python>
squares = [x**2 for x in range(10)]
```
This code generates a list of squares for numbers 0 to 9.

### Generator Expressions
Similar to list comprehensions, but for generating items lazily (on-demand):
```<python>
squares_gen = (x**2 for x in range(10))
```
### We can use * to combine lists

We can use * to combine lists together.
More specifically, when put in front of a list, the * causes the list to expand itself into its container (eg another list)
```<python>
a = [1, 2]
b = [3, 4]
b = [5, 6]
ls = [*a, *b, 100, *c]
print(ls) # [1, 2 ,3 ,4 ,100 ,5 ,6]
```
### We can use * to unpack lists

Let’s say we have a list containing some dog info — the first element is its name, the second element is its age, and the rest are its favourite food.
```<python>
dog=["rocky", 5, "chicken", "fish", "pork"]
name, age, *fav_food = dog
print(name) # "rocky"
print(age) # 5
print(fav_food) # ["chicken", "fish", "pork"]
```
Here, rocky and 5 are assigned to name and age as they are the first 2 elements.
However, *fav_food is assigned to everything else and catches all unassigned elements as a list.

### Using * unpack a list as function arguments

Let’s say we have a simple function that takes in (a, b, c) and prints them
```<python>
def test(a,b,c):
    print(f"{a=} {b=} {c=}")

test(4,5,6) # a=4 b=5 c=6
```
If we have a list containing 3 elements, we can pass it into this function using the * operator to unpack it.
The * operator unpacks the list’s elements into its container.
```<python>
numbers = [1, 2, 3]
test(*numbers)
```
Here, given that numbers = [1, 2, 3], test(*numbers) is the same as test(1, 2, 3)
Note that in this case, test(a, b, c) takes in exactly 3 arguments, so our input list must contain exactly 3 arguments.

### zip() to iterate through 2 lists concurrently

The built-in zip() function allows us to iterate through 1 or more lists concurrently.
```<python>
fruits = ["apple", "orange", "pear"]
prices = [4, 5, 6]

for f, p in zip(fruits, prices):
    print(f, p)
```
We can iterate through 3 or even more lists concurrently if we wish to:
```<python>
fruits = ["apple", "orange", "pear"]
prices = [4, 5, 6]
recipes = ["pie", "juice", "cake"]
for f, p, r in zip(fruits, prices, recipes):
    print(f, p, r)
```
### enumerate() to generate both index and value during iteration
If we wish to generate both the index and value of our list element during iteration, we can consider using the built-in enumerate() function.
```<python>
fruits = ["apple", "orange", "pear"]
for index, f in fruits:
    print(index, f)
```
### .sort() vs sorted()
Both .sort() and sorted() sorts a list, but there is one key difference.
.sort() returns nothing and is done in place — meaning that the original list itself becomes sorted.
```<python>
ls = [1, 4, 2, 3]
new = ls.sort()
print(new) # none
print(ls) # [1, 2, 3, 4]
```
sorted() creates and returns a sorted copy of our list — meaning that the original list remains as it is and does not get changed. Which can be useful if we want to preserve the original order of things for some reason.
```<python>
new = ls.sorted()
print(new) # [1, 2, 3, 4]
print(ls) # [1, 4, 2, 3]
```
### sort() with custom condition
This works for both .sort() and sorted(), but let’s just use .sort() as our example. By default, .sort() sorts our numbers in ascending order .
```<python>
ls = [38, 19, 22]
ls.sort()
print(ls) # [19, 22, 38]
```
If we wish to sort by a custom condition, we can pass in our custom function into the key keyword argument. Let’s say we want to sort by the last digit to get [22, 38, 19]
```<python>
def condition(num):
    return num % 10
ls.sort(key=condition)
print(ls) # [22, 38, 19]
```
We can shorten this using an equivalent lambda function if we want to
```<python>
ls.sort(key=condition n:n%10)
print(ls) # [22, 38, 19]
```
### List comprehension
Let’s say we have a list of fruits, and we want to convert them into uppercase. This is one basic we which we might go about doing this:
```<python>
fruits = ['apple', 'banana', 'pear']
new = []
for f in fruits:
    new.append(f.upper())
print(new) # [ "APPLE", "BANANA", "PEAR"]
```
However, we can use list comprehension to do this more elegantly in one line of code. Here, the .upper() transformation is applied inside the list comprehension itself.
```<python>
new = [f.upper() for f in fruits]
print(new) # [ "APPLE", "BANANA", "PEAR"]
```
We can add a conditional statement to filter fruits that we wish to keep. For instance, let’s keep only fruits that have a length of 5 or more:
```<python>
new = [f.upper() for f in fruits if len(f) >=5]
print(new) # [ "APPLE", "BANANA"]
```
### Tuples vs Lists
Tuples are essentially immutable lists. Which means that we cannot mutate our tuple (add/remove stuff) after we create our tuple.
We define a tuple using normal brackets instead of square brackets:
```<python>
ls = [1, 2, 3]
ls.append(4) # NO ERROR
tup = (1, 2, 3)
tup.append(4) # ERROR
```
Disadvantages of using tuples over lists:
- because tuples are immutable, we cannot add new elements to our tuple.
- because tuples are immutable, we cannot remove elements from our tuple.
Advantages of using tuples over lists:
- tuples are immutable, which means they are hashable
- tuples are hashable, which means they can be used as dictionary keys (lists can’t)
- tuples are hashable, which means they can be added into a set (lists can’t)

### The .insert(index, element) method
We are probably familiar with the .append() method of a list, which simply adds a new element to the back of a list.
But did you know that we also have the .insert() method, which puts a new element at any index we desire?
Inserting ‘AAA’ into index 0 — ‘AAA’ will be at index 0 in our list, and everything else will be pushed back by 1 index.
```<python>
fruits = ['apple', 'banana', 'pear']
ls.insert(1, "AAAA")
print(ls) # [ "apple", "AAAA", "banana", "pear"]
```
Note — all elements after our inserted index will be pushed back by 1 index, which means that this operation takes O(n) time, or has a linear time complexity. Which just means that this might be slow if we have many many elements in our list.

### The .extend(other_list) method
We can use the .extend() method to add all elements in one list to the back of another.
Here in a.extend(b), we add everything from b into a. And b remains unchanged:
```<python>
a = [1, 2]
b = [3, 4]
a.extend(b)
print(a) # [1, 2, 3, 4]
print(b) # [3, 4]
```
Technically, we can do a = a + b , but this method creates an entirely new list, then assigns it to a. Which makes this method less memory efficient.
```<python>
list[start:end] = [1, 2, 3]
```
We can replace elements in lists using list[index] = new_element.
But did you know that we can replace a range of elements this way?
```<python>
ls ["apple", "boy", "cat", "dog", "eve"]
ls[0:3] = [1, 2, 3]
print(ls) # [1, 2, 3, "dog", "eve"]
```
- here, ls[0:3] means [‘apple’, ‘boy’, ‘cat’]
- ls[0:3] = [1, 2, 3] means Python will replace [‘apple’, ‘boy’, ‘cat’] with [1, 2, 3]
Note — the lengths of the ranges do not need to match. 
We can replace a range of length 3 with only 1 element, just like below:
```<python>
ls ["apple", "boy", "cat", "dog", "eve"]
ls[1:4] = [100]
print(ls) # ["apple", 100, "eve"]
```

### links
- https://pep8.org/
- https://diveintopython3.net/
- https://github.com/github/gitignore 
- https://docs.python-guide.org/
- https://docs.python-guide.org/writing/structure/
- https://docs.python-guide.org/writing/style/#zen-of-python
- https://realpython.com/introduction-to-python-generators/
- https://realpython.com/async-io-python/
- https://flask.palletsprojects.com/en/stable/async-await/#when-to-use-quart-instead

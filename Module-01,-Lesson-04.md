# Lists and range 
Let us start with the following python code

```python
for i in [0,1,2,3]:
    print(i) 
```
What does it do? What if we were to print numbers till 10? Till 100? Till 1000? How would you do it? There is a convinient function called `range()`. Let us see how to use it. Same code can be written as: 
```python
for i in range(4) :
    print(i) 
```
Also try the following in the output window (mu) and try to read what it says. This is one easy way to get help on different functions in python. 

`>>>help(range)`

Finally, try the following 
```python
for i in range(-100,100, 25) :
    print(i) 
```
We will use this later today. 

# What is a function in math? 
It takes in one or more input and returns exactly one output. Given a set of inputs, the output is always exactly the same. Python functions are somewhat similar but not exactly the same. Let us look at a  few functions in python 

```python
def x_square(x):
    return x*x 

for x in range(-10,10, 5) :
    y = x_square(x) 
    print("x={} , y={}".format(x,y))
```
What about 
```python
import math 
def x_cube(x):
    return math.pow(x, 3)   

for x in range(-10,10, 5) :
    y = x_cube(x) 
    print("x={} , y={}".format(x,y))
```
I sneaked in a new import - `math`. Do you know what does it do? Try `>>>help(math.pow)` . What other functions do you know about? Do you know what does it mean to plot a function in X-Y plane? 

# Teaching your turtle about functions
Let us see an example of using math function in python. 
## Printing values of a function 
```python 

def line(x):
    return 3 * x

def print_function_values(function, x_values, color_name):
    for x in x_values:
        y = function(x)
        print("x={} , y={}".format(x, y))

if __name__ == '__main__':

    x_list = []
    for i in range(-500, 500, 100):
        x_list.append(i)

    print_function_values(line, x_list, 'red')
```
## Turtle can plot 
* First, a helper function. Download [code for drawing XY coordinates](https://raw.githubusercontent.com/abhijat01/py4kids.l1.2019/master/module-01/lesson04/XY.py) 
* Let us look at `append()` and `enumerate()`
* now [Download the turtle function for plotting ](https://raw.githubusercontent.com/abhijat01/py4kids.l1.2019/master/module-01/lesson04/function_graph.py)

Homework  (can be done in class): 
* Add a color option 
* Add a bias term to line 
* Use `x^2`  and `x^3` 
* Try `sin(x)` 
* How about `math.exp(x)`?
* You must have noticed that there are times when your Turtle disappears. Do you know why it disappears? How can you make Turtle spend most of it's time on the screen? You may be asked to discuss this in the next class. 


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
Also try the following in the output window (mu) and try to read what it says. This is pretty easy way to get help on different functions in python. 

`>>>help(range)`

Finally, try the following 
```python
for i in range(-100,100, 25) :
    print(i) 
```
We will use this later today. 

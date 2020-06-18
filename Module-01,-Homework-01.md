# Coding homework - Finding factors
You will complete writing a function that finds all factors of whole numbers larger than 2. This could be a way to figure out if a number is prime but we will look into that a little later if we decide to play with secret messages. 

Copy the following python code into a file named `factors.py` then run it. 

```python
def find_factors(num):
    factors = []
    # TODO - finish this code - find all factors of "num" and append  to the
    # factors list
    return factors


def check(number, expected_factors):
    computed_factors = find_factors(number)
    computed_factors = set(computed_factors)
    found_error = False
    for e in expected_factors:
        if not (e in computed_factors):
            print("you missed \"{}\"".format(e))
            found_error = True
    assert (found_error is False), (
        "Your find_factors does not seem to be working. You missed  one or more factors of {}".format(number))
    found_error = expected_factors != computed_factors
    assert (found_error is False), "Your find_factors does not seem to be working. " \
                        "Seems like you missed a few factors of {}".format(number)
    if not expected_factors:
        print(
            "Good job! {} is prime  and your program figured it out since it could not find any factors".format(number))
    else:
        print("Good job! You found all factors of {}".format(number))


if __name__ == '__main__':
    check(40, set([2, 4, 5, 8, 10, 20]))
    check(79, set([]))

```
When you run it without making any changes, output should look somewhat similar to this 
```
you missed "2"
you missed "4"
you missed "5"
you missed "8"
you missed "10"
you missed "20"
Traceback (most recent call last):
  File "C:/Users/vatsyaya/mu_code/py4kids.l1/turtles/prime.py", line 31, in <module>
    check(40, set([2, 4, 5, 8, 10, 20]))
  File "C:/Users/vatsyaya/mu_code/py4kids.l1/turtles/prime.py", line 19, in check
    assert (found_error is False), (
AssertionError: Your find_factors does not seem to be working. You missed  one or more factors of 40
```
You need to finish `find_factors(num)` function. This function takes one input, `num` and returns a list containing all the factors of `num`. If your code works correctly, you should see the following output when you run it. 
```
Good job! You found all factors of 40
Good job! 79 is prime  and your program figured it out since it could not find any factors
``` 
## Hints 
* Create a list of all possible factors - remember `range()`?
* From a list of all possible factor, check which ones actually are factors. Add these to the factors list. 
* To check if A is a factor of B, you can use the `%` operator. 

### More hints 
The following portion describes what you need to do in python. This description, however, is not in python. You will need to convert this description into corresponding python code. 
```
find_factors(num):
  factors := empty list 
  for i from 1 to num-1
     if i is a factor of num 
        add i to list of factors 
  return factors 
```
Once your code starts working, you can discuss with others about how to make it a little faster. We will discuss it in our class after every finishes this homework. 
# Reading and exercises 
You should read the following sections of the [quick overview](http://opensask.ca/Python/Overview/QuickOverview.html)
* 1.1 
* 1.3 
* 1.4 
* 1.5 - including the "Check your understanding portions"
* 1.6 
* 1.7
* 1.8 
* 1.9 
* 1.10 
* 1.12 
* 1.13
* 1.14 
* 1.15 

Note that I have skipped sections 1.2 and 1.11.  

* Make sure you finish "check your understanding" quiz. 
* These sections contain small coding exercises that you can complete on the website. Makes sure you complete all the exercises.  

There will be an online quiz sometime soon and you will be asked questions from this reading. 

## Reeborg
You job is to make [Reeborg](http://opensask.ca/reeborg/?lang=en&mode=python&menu=worlds/menus/sk_menu.json&name=Step%200) reach the top right corner of the square. You need to write the following two functions and use them in your code.  
* Create a function `turn_right()` which should make Reeborg turn right. Remember that for turning right, Reeborg needs to make 3 left turns.
* Create a function `move_n(n)` which  should make the Reeborg move `n` spaces forward in the direction it is facing.  

You should not simply list a set of move() and left() commands manually to make the Reeborg reach top right corner starting from bottom left.  
 




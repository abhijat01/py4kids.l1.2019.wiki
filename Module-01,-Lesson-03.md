## Libraries and code reuse 
Use turtle as an example. How is operating system an example of code reuse? Talk about abstractions. 

## Using keyboard to move your turtle
You have already seen the turtle. We will now learn to make the turtle obey the commands you give it from the keyboard. Copy the following code over to your editor and run it. Watch the output window carefully. What do you see? 
Can you make the turtle go back when you press "b"? 

```python 
import turtle

def left():
    print("left")
    turtle.left(90)

def right():
    print("right")

def forward():
    print("forward")
    turtle.forward(10)

def backward():
    print("backward!")

turtle.shape('turtle')
turtle.onkey(left, "l")
turtle.onkey(right, "r")
turtle.onkeypress(forward, "f")
turtle.onkeypress(backward, "b")

turtle.goto(0,0)

turtle.listen()
turtle.Screen().mainloop()
```
### Things to do in class
* Can you change `right()` function to make the turtle turn right and change `backward()` and make the turtle go backward? 

## Homework
* Add two more functions - `start_drawing()` and `stop_drawing()`, bind them to two keys (say, "u" and "d"). When you press "u", `stop_drawing()` should be called and turtle should stop drawing when you move it. When you press "d", `start_drawing()` should be called and turtle should draw when you move it. Hint: Use  `turtle.penup()` and `turtle.pendown()` 
* Did you notice the difference between `onkeypress()` and `onkey()`? If you could not figure it out, experiment and see what happens when you use one or the other. 
* Change `left()` and `write()` functions so that your turtle can turn at other angles. Or you can write different functions and bind them to different keys. 
* Do you really need both `left()` and `right()`?   
* What cool things can you think of making your turtle do when you press certain keys? Write code to make your turtle do two of those things. May be you can make it change pen color. Or even the size of the pen (it's thickness). 

You should use the [[references|References]] page for find out more about what turtle can do. 
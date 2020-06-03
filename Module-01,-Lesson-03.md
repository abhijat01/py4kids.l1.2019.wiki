## Using keyboard with your turtle
You have already seen how to use turtle. We will now learn to make the turtle obey the commands you give it from the keyboard. Copy the following code over to your editor and run it. Watch the output window carefully. What do you see? 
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

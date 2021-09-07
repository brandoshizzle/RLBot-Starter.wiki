# How to write code in Python

Your bot will be written in Python and will almost exclusively consist of "if/elif/else" statements. 

### if / else
An if/else statement looks like this:

```python
if car.speed < 500:
    controls.throttle = 1.0
else:
    controls.throttle = 0
```

You can copy this code using the little clipboard at the top right corner and paste it into your code, then change it.

**You don't need to have an "else", you can just have an if!**

### if / elif / else
If you want to get spicy and have 3 or more options, you can use an "else if" called elif:

```python
if car.speed < 500:
    controls.throttle = 0.5
elif car.speed < 1000:
    controls.throttle = 1.0
else:
    controls.throttle = 0
```

### Comments
You should use comments in your code to help document your thoughts. Start a line with # to comment:

```python
# Car will accelerate to a top speed of 500
# When car is going slow, apply throttle
if car.speed < 500:
    controls.throttle = 1.0
# If car speed is 500 or faster, turn the throttle off
else:
    controls.throttle = 0
```

### Keep in mind
- Indenting matters - look at how my code is indented
- Compare things using `==` (equals), `>`, `<`, `>=`, `<=`
- End your `if` and `else` lines with a colon

Open up "bot_actions.py" and you should see something like this:
```python
def bot_actions(
    self,
    packet,
    controls,
    car,
    ball,
    teammate,
    opponent_1,
    opponent_2,
    my_net,
    opponent_net,
):
    
    # YOUR CODE GOES BELOW HERE

    # By default we will chase the ball, but target_location can be changed later
    target_location = ball.location

    # YOUR CODE GOES ABOVE HERE
    # Don't change this
    return controls, target_location, quick_chat
```
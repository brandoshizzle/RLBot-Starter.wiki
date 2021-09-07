# How to write code in Python

Your bot will be written in Python and will almost exclusively consist of "if/elif/else" statements. Those look like this:

```python
if car.speed < 500:
    controls.throttle = 1.0
else:
    controls.throttle = 0
```

You can copy this code using the little clipboard at the top right corner and paste it into your code, then change it.

If you want to get spicy and have 3 or more options, you can use an "else if" called elif:

```python
if car.speed < 500:
    controls.throttle = 0.5
elif car.speed < 1000:
    controls.throttle = 1.0
else:
    controls.throttle = 0
```

You should use comments in your code to help document your thoughts. Start a line with # to comment:

```python
# Car will accelerate to a top speed of 500
# When car is going slow, apply throttle
if car.speed < 500:
    controls.throttle = 1.0
# If car is faster than 500, turn the throttle off
else:
    controls.throttle = 0
```
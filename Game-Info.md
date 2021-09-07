RLBot gives you different information about the cars, ball, and the field. You'll want to use this to decide what to do.

### Your Car
Here's a list of info you can get about your car. Use these in IF/ELSE statements like:

```python
if car.speed > 500 and car.boost == 0:
  controls.boost = True
else:
  controls.boost = False
```

Here's a full list of things:

```python
# ex. To get the car's speed, use "car.speed"
#     To get the car's boost, use "car.boost", etc.

car = {
    # Basic things
    speed, # Range of 0 (stopped) to 2300 (max speed)
    boost, # Range of 0 (none) to 100 (full)
    on_floor, # Is the car on the stadium floor (True or False)
    wheels_touching, # Is the car on the floor OR walls (True or False)
    in_own_half, # Is the car in it's own half (True or False)

    # Measurements
    distance_to(THING.location), # Replace thing with "ball", "teammate", etc
    angle_to(THING.location), # Replace thing with "ball", etc. (Returns 0 if directly ahead)
    get_closest_boost(), # Returns info about the closest boost pad
        # ex. Go to closest boost pad
        # pad = car.get_closest_boost()
        # controls.steering = car.steer_towards(pad.location)
    get_closest_big_boost(), # Returns info about the closest BIG boost pad
        # ex. Go to closest BIG boost pad
        # pad = car.get_closest_big_boost()
        # controls.steering = car.steer_towards(pad.location)

    # Advanced things
    location: {x,y,z},
    velocity: {x,y,z},
    pitch, # Range of -1 to 1
    roll,  # Range of -1 to 1
}
```

### teammate, opponent_1, opponent_2
You can get all the same information that you get from your car. Here's two examples:

```python
# If my teammate is in our half, steer my bot towards them
if teammate.in_own_half == True:
  controls.steering = car.steer_towards(teammate.location)

# or maybe...
# If my opponent is close to me, jump!
if car.distance_to(opponent_1.location) < 500:
  controls.jump = True
```

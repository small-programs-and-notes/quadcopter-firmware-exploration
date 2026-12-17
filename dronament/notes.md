

Thrust to weight ratio is typically:

- 3:1 to 5:1

The bigger the thrust to weight, the better.

Without measuring, it is estimated that a 8250 motor produces 22g of static trust.

With 4 motors, that's 88g of thrust.

Therefore, it would probably be best if the frame + electronics + batteries weigh in between:

- $88/5 g \approx 17 g$ to $88/3 g \approx 30 g$

We can probably go even heavier but it's probably going to be less maneuverable.

# TODO

- [] adjust the motor hole (increase
- [] make holes suitable for flight controller holes

# To Think

- [] so essentially, it might be that it's too heavy
- [] we gotta think about the wire routing
- [] it might also be too thin, thus, less durable
- [] also think about the air way blockage. If it blocks the path of the air way too much (thus creating turbulent air surrounding the propellers), we must 
  - decrease the motor cup drop distance, such that there's more vertical gap between the propeller and the drone frame
  - make the frame a bit more aero-dynamic around the propeller
  - increase the drone frame diameter such that it gets further from the FC

# Logs

## 680mAh battery

2:26 voltage starts sagging

restart then 1:28 after no more authority

restart at 3.94V then after 0:44, no more authority at 3.88V

Essentially, at 57g, 75mm frame diameter, it flies sluggish, and i term drfit is kinda crazy. This is on the version 5 or so frame.

## 380mAh battery

4:22 total loss of authority at 3.77V no load

on the 380mAh battery, the whole thing weighs 47g

### lighter frame

with the version 7 frame, it weighs 44g

Loss of authority at 4:07, 3.77V no load

restar then 1:23 loss of authority, 3.71V no load

restart at 0:37 no more authority, 3.63V

### without motor cups

weight is still 44g to 43g

### version 8 frame

so version 8 is a 85mm diameter frame (because want the air flow of the props to not get obstructed by the flight controller).

Also, removed the motor cups, added chamfer to regions underneath the propellers

weight: 43g with 380mAh battery

6:45 flight time, 3.3V no load

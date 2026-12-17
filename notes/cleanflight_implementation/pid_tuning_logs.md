# Description

Just a log of PID changes

# Base

- roll: 40, 40, 30
- pitch: 58, 50, 35
- yaw: 70, 45
- angle: 50

# 1

- angle: 36
- reason: i tested angle-mode, and it's pretty stable, but moving to acro-mode gives oscillation

# 2

- angle: 32
- reason: still some steady state oscillation for step input

# 3

- angle: 25
- reason: just a bit of steady state oscillation
- note: less oscillation for step input, but seems like hover has more tiny oscillation

# 4

- angle: 20
- reason: trying to completely eliminate oscillation for impulse input
- note: I guess maybe i was just imagining the steady state hover oscillation. The control is a lot more sluggish, but step impulse has oscillation that dies out really quickly (but there's still some oscillation)

# 5

- angle: 15
- reason: trying to completely eliminate oscillation for impulse input
- note: steady state oscillation seems to be less, step input oscillation slows a lot quicker, but it's a lot less responsive, and there's a lot more inertia, in the sense that it has some resistance to a quick centered stick.

# 6

- angle: 10
- reason: trying to see whether it's possible to completely eliminate angle mode impulse input oscillation
- note: incredibly sluggish. It's almost like acro mode, like moving in like a viscous fluid. 

# 7

- angle: 22
- p roll: 58
- i roll: 58
- d roll: 35
- reason: because the quad is approximately symmetric across both pitch and roll axis.
- note: seems fine

# 8

- p roll and p pitch: 40
- i roll and i pitch: 40
- d roll and d pitch: 50
- reason: acro mode has some oscillation for fast movements
- note: flight was really short because battery kinda was running out, overall dynamics seems the same, but there seems to be some sort of jitter noise, which should be investigated in the black box further

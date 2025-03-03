Welcome to the racing-api wiki!

| field | Description | iRacing | Assetto Corsa | AC Competizione |
|---|---|---|---|---|
| **float** player.car.throttle | Player throttle pedal input (from 0 to 1) | ✔ | ✔ | ✔ |
| **float** player.car.brake | Player brake pedal input (from 0 to 1) | ✔ | ✔ | ✔ |
| **float** player.car.clutch | Player clutch pedal input (from 0 to 1) | ✔ | ✔ | ✔ |
| **float** player.car.fuel | Amount of fuel remaining in kg | ✔ | ✔ | ✔ |
| **float** player.car.rpm | Player engine RPM | ✔ | ✔ | ✔ |
| **float** player.car.speedKph | Player car speed in Kilometers per Hour | ✔ | ✔ | ✔ |
| **float** player.car.speedMph | Player car speed in Miles per Hour | ✔ | ✔ | ✔ |
| **int** player.car.gear | Player car current selected gear ("**0**" stands for reverse, "**1**" for neutral, "**>1**" 1, 2, 3, etc..) | ✔ | ✔ | ✔ |
| **float** player.car.steeringAngle | Player car current steering angle in percents, where "**100**" stands for +360 degrees (clockwise), "**-100**" stands for -360 degrees | ✔ | ✔ | ✔ |
| **float** player.car.steeringAngleMax | Player car current maximal steering angle in percents, where "**100**" stands for +360 degrees (clockwise), "**-100**" stands for -360 degrees | ✔ | ✔ | ✔ |
| **float** player.car.velocity[3] | Player car velocity vector in global coordinates | ❌ | ✔ | ✔ |
| **float** player.car.acceleration[3] | Player car acceleration vector in global coordinates | ❌ | ✔ | ✔ |
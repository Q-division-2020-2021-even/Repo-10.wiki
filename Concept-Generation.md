# Activity-1
## Identify Functions
|Sl.no| Functions from user perspective | Functions from designer perspective |
|-----|---------------------------------|-------------------------------------|
|01| Carry load from one end to other end of the rope | Indicate whether the bot is gripping the rope tightly |
|02| | Gripping the rope properly|
|03| | Holding the rope|
|04| | Moving on the rope|
|05| | Indicate when it is overloaded|
|06| | Unloading the load at the destination|
|07| | Indicate after reaching the destination|
|08| | Move in the horizontal direction|
|09| | Indicate when it is about to move|
|10| | Stop when there is an obstacle ahead|
|11| | Balancing on the rope while carrying the load|
|12| | Speed Detection|
|13| | Obstacle Detection|

# Activity-2
## Function Tree
|MOVING ON THE ROPE|HOLDING THE LOAD|INDICATIONS|CONTROLLING THE BOT|
|------------------|----------------|-----------|-------------------|
|Gripping the rope|Unloading the load|Indicate whether the bot is gripping the rope tightly|Infrared sensors|
|Moving in horizontal direction|Balancing on the rope while carrying the load|Indicate when the rope is about to move|Obstacle sensors|
|Stop when there is an obstacle ahead|Indicate when it is overloaded|  |# Speed control by using variable speed motors|
|  |Alert after reaching the destintion| 

# Activity-3
## Morphological chart
|Subfunctions|Means 1|Means 2|Means 3|Means 4|
|------------|-------|-------|-------|-------|
Indicaticating|Laser|Buzzer|LED light|SMS by GSM 900A|
Gripping the rope|Rollers|Self -locking grippers|Rope clamp|wheels|
Overload detection|Ardunio|PR12-2DC|overload sensors|Load cell|	
unloading|conveyor belt(1100 miniature conveyor belt)|Robotic Arm|Rack and pinion mechanism|	
Carrying the load|Hook|Container|Robotic Arm|	
Obstacle detection|SONAR Sensors|IR Obstacle sensors|Ultrasonic sensors|IR Proximity Sensors|
Speed detection|Photoelectric speed sensor|Speed IR Sensors|Arduino|SNG-QPLA-000|

# Activity-4
## Which means have you used in the concept?

|Subfunctions| Concept 1 | Concept 2 | Concept 3 | Concept 4 | Is unique? |
|------------|-----------|-----------|-----------|-----------|------------|
|Indicating| Buzzer | Buzzer | LED | GSM 900 A|
|Gripping the rope | Self locking grippers | Wheels | Self locking grippers | Rollers |
|Overload detection| Arduino | Arduino | Arduino | Arduino |
|Unloading| Rack and Pinon | Rack and Pinion | Robotic Arm | Rack and Pinion |
|Carrying the  load | Container | Hook | Container | Container |
|Obstacle Detection | SONAR Sensors | SONAR Sensors | IR Obstacle senor | IR Obstacle Sensors |
|Speed Detection | Arduino | Photoelectric speed sensor | IR Speed Sensor | Arduino |			
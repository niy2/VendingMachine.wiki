The PS_2 joystick is a thumb operated device, that when we are going to use it, it offers a convenient way of getting operator input. It consists of two potentiometers and a push button switch. The two potentiometers indicate which direction the potentiometer is being pushed. The switch sends a low (or ground) when the joy stick knob is pressed. 
## The connection of Joystick
![](https://i1.wp.com/henrysbench.capnfatz.com/wp-content/uploads/2015/09/Arduino-PS2-Joystick-Pin-Outs.png?w=597)
This input device interfaces to your Arduino via five pins.   Three of which are inputs to your Arduino, while the remaining two supply voltage and ground.
The X, Y, Key pin need to connect to the analog pins in Arduino.
## The Output Orientation of Joystick
The graphic below shows the X and Y directions and also gives an indication of how the outputs will respond when the joystick is pushed in various directions. The X has 0~1023 to indicate the position of X, and the Y also has 0~1023 to indicate the position of Y. The key is the same as a normal switch. 

![](https://i2.wp.com/henrysbench.capnfatz.com/wp-content/uploads/2015/09/Arduino-PS2-Joystick-Output-Orientation.png?w=489)
[1]

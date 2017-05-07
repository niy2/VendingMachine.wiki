Beside what we've accomplished, we also spent a lot of our time (50 hours minimal) working on some other features, which didn't work's very well, that can be added into our project in the future.

## 3.2" TFT LCD Touch Screen

For our project, we can add a touch screen for customers to choose items. However, due to the time issue and lack of LCD Adjustable Shield, we are unable make the touch screen touchable. What we have is just to make the touch screen display buttons and certain images.

With the shield and Arduino Mega, we can create several buttons, which are touchable, on the LCD touch screen for customers to choose instead of using joystick to select items.

![](https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcTJ4EgkJK443LkxJJJ6y-mrT6wMIFmgS0WdHovDQvoczdAC-PXx)

## EasyVR3

EasyVR3 is a speech recognition module. It can recognize customers' voice and according their voice of numbers to drive the servo motor to spin. Though we have bought this device and tried many times to upload data to it, it failed and unable to run. We guess the problem is that there might be some problem of this chip. Another assumption is that if we connect the digital pin 0 and 1, the device won't able to run. Whereas, due to lack of time, we can't purchase another chip because the shipping time is too long.

![](http://www.veear.eu/wp/wp-content/uploads/veear.eu/2015/04/easyv3-assembly-e1427903969421-300x293.jpg)

##I2C Communication 

Since our project is using two arduino to run the vending machine, one connects to RFID and LCD, the other one connects to joystick, LED and four servo motors. Therefore, how to communicate with each arduino is a crucial point for our project. Firstly, we try to use Master Writer/Slave Receiver via the I2C synchronous serial protocol. However, when we use this method of communication, it affects the operation of RFID system, in other words, when we tap RFID card, the chip can't read the data of RFID tag. Hence, we use DigitalWirte and DigitalRead to read and receive value from digital pin and analog pin of two arduinos instead of using I2C to communicate each other. Until now, we haven't figure out the reason why the I2C communication won't work, but we believe in the future, we can apply this method to our further improvement.

![](https://www.arduino.cc/en/uploads/Tutorial/Master_Sender_bb.png)


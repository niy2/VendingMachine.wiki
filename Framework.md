In this part is about how did we build the framework of our project.

## Overview

The whole project contained two parts, which originally designed as an I2C master-slave system; however, due to some unknown interaction between Wire functions and MFRC522 functions, we have to simplify it, Which details will be discussed in the section "further improvements".

The first Arduino controls the RFID reader and the LCD screen; the second one controls four motors, four LEDs and the joystick. We ask users to select item first (using joystick), then tap the tag, and the motor shall push the item out.


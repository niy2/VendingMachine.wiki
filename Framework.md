In this part is about how did we build the framework of our project.

## Overview

The whole project contained two parts, which originally designed as an I2C master-slave system; however, due to some unknown interaction between Wire functions and MFRC522 functions, we have to simplify it, Which details will be discussed in the section "further improvements".

The first Arduino controls the RFID reader and the LCD screen; the second one controls four motors, four LEDs and the joystick. We ask users to select item first (using joystick), then tap the tag, and the motor shall push the item out.

## Frist Arduino

The code is designed based on a state machine. The original design of this part contains 21 states, it was a very miscellaneous system, and more then 500 lines of code. Some of which are proved being useless and superfluous later. We cut the first version into the second one, which contain 18 states. Although the simplify doesn't seem very impressed, it actually cut half of the procedure, thanks to the new method we found of writing data into RFID tags. Right after that change, when we combine RFID with motor, we realized a big issue existing in the code: the sequence. 

The first two generation allow us to choose item from the Serial (since we didn't finish coding the joystick yet), so we put the states related to selecting items in the front, the "TAP" parts are put at the last of all state. This works fine if works along, but not with the second Arduino. Thus, we made a totally change of our state machine to turn it upside down. We rewrote most of the code and finally shrink it into a seven-state machine. 
        
    const int ST = 0;
        //const int I = 1;
        const int S = 2;
        const int G = 3;
        //const int PTAP = 4;
        //const int G_c = 5;
        //const int G_d = 6;
        const int TAP = 7;
        const int Error = 8;
        const int F = 9;
        const int T = 10;
The code above shows part of the procedure how we shrink the original code step by step.
   
#### State ST 

        Start state, print welcome page onto the LCD.
        lcd.clear();
        lcd.print("Welcome!");
        lcd.setCursor(0, 1);
        lcd.print("Please select");
        Serial.print(balance1);
     
        state = S;
        digitalWrite(A3,LOW);


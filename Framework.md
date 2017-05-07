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


#### State I

Wait the signal trans from the second Arduino and determine the item that are selected.

        recive_a = (analogRead(A0)>500)?1:0;
        recive_b =  (analogRead(A1)>500)?1:0;
        ssww= analogRead(A2);
 
        if (ssww)
        {
          return;
        }
        if ((recive_a==0)&&(recive_b==0))
        {
          price = p1;
          state = G;
          item = 1;
        }
        else if ((recive_a==0)&&(recive_b==1))
        {
          price = p2;
          state = G;
          item = 3;
        }
        else if ((recive_a==1)&&(recive_b==0))
        {
          price = p3;
          state = G;
          item = 2;
        }
        else if ((recive_a==1)&&(recive_b==1))
        {
          price = p4;
          state = G;
          item = 4;
        }
        break;

#### State G

Print the selected result and the price.

        lcd.clear();
        lcd.setCursor(0, 0);
        lcd.print("Item selected:");
        lcd.print(item);
        lcd.setCursor(0, 1);
        lcd.print("$");
        lcd.print(price);
        lcd.print("Please tap");
//        time1 = millis();

        state= TAP;

#### State TAP

Most complex code in our project. This part makes sure it is a usable card, reads balance from the tag, writes balance left, judges if sufficient money is left in the card to buy the snack (or our Arduino mega) and then gives order to the other Arduino to send out snacks (or our mage if he really got that much money).

#### State Error

If the card is readable but not one of our cards, this it the state where they go. 

        lcd.clear();

        for (byte i = 0; i < mfrc522.uid.size; i++)
        {
          Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
          Serial.print(mfrc522.uid.uidByte[i], HEX);
        }
        lcd.print("Card deneied");
        time1 = millis();
        
        state = T;

(The Serial prints are here only to ensure there wasn't any possible harmful modify on other MIFARE RFID cards. We believe there should be certain kinds of protection of other id cards, yet no one would take the risk)

#### State T

Wait for 3 seconds, for motor to spin and balance could last for 3 seconds on the LCD screen.

        time2 = millis();
         

        if ((time2 - time1) >= 3000)
          state = ST;
        else
          state = T;
       break;
"time1" was set up in both TAP and Error states.

#### State F

This state probably means not enough mana to create more money. 

        lcd.clear();
        lcd.print("Not enough mana.");
        time1 = millis();
        state = T;
        break;

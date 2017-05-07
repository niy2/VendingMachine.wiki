Users can use RFID to buy things in our vending machine.

## RFID 

Check is there a card attach and read the unique ID of the card.
  
       if ( ! mfrc522.PICC_IsNewCardPresent())
        {
          return;
        }// Select one of the cards
        if ( ! mfrc522.PICC_ReadCardSerial())
        {
          return;
        }

        dump_byte_array(mfrc522.uid.uidByte, mfrc522.uid.size);
        MFRC522::PICC_Type piccType = mfrc522.PICC_GetType(mfrc522.uid.sak);
        Serial.println(mfrc522.PICC_GetTypeName(piccType));
         if (    piccType != MFRC522::PICC_TYPE_MIFARE_MINI
        &&  piccType != MFRC522::PICC_TYPE_MIFARE_1K
        &&  piccType != MFRC522::PICC_TYPE_MIFARE_4K) {
        Serial.println(F("This sample only works with MIFARE Classic cards."));
        return;
        }

Recognize particular customers, see if the unique ID of the tag match or not.
 
     if (!((content.substring(1) == "55 51 12 53")||(content.substring(1) == "EB F3 14 16")))

Read data from RFID tag.

     status = (MFRC522::StatusCode) mfrc522.MIFARE_Read(blockAddr, buffer, &size);

Write data into RFID tag

    dump_byte_array(dataBlockv, 16); Serial.println();
    status = (MFRC522::StatusCode)  
    mfrc522.MIFARE_Write(blockAddr, dataBlockv, 16);

Since the data store in the tag is bytes and we want to store double variable into the tag, therefore, we need to transfer double to bytes when we write the data(store money into tag) and transfer bytes to double when we read the balance from the tag.

Transfer data from byte to double and then subtract the price of goods.

        void CharToByte(char* chars, byte* bytes, unsigned int count){
        for(unsigned int i = 0; i < count; i++)
        bytes[i] = (byte)chars[i];
        }
        byteToChar(buffer,balancec1,16);
        balance1 = atof(balancec1)-price;

Transfer data from double to byte and stored in the block of RFID tag.

         void ByteToChar(byte* bytes, char* chars, unsigned int count){
         for(unsigned int i = 0; i < count; i++)
         chars[i] = (char)bytes[i];
         }
         dtostrf(balance1,2,2,balancec1);
         CharToByte(balancec1,dataBlockv,16);

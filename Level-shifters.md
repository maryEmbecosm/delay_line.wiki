The level shifters are necessary to be able to link the Arduino (5v) to the MyStorm (3.3v). They form two separate, similar circuits to convert 5v to 3.3v and 3.3v to 5v.

They shall be held in <container> and connect to the circuits using a 6 pin connector; 
* pin0 = GND (yellow), 
* pin1 = 5V power (pink),
* pin2 = 5V input (red),
* pin3 = 3.3V input (red),
* pin4 = 5V output (black),
* pin5 = 3.3V output (black).

The 5v to 3.3v circuit works; when input = 5v, output = 3.36v.
And the 3.3v to 5v circuit works; when input = 3.3v, output = 5.05v.

---
5v to 3.3v
![](https://github.com/maryEmbecosm/delay_line/blob/master/shifter1_schem.png)

3.3v to 5v
![](https://github.com/maryEmbecosm/delay_line/blob/master/shifter2_schem.png)

---
Components:
* R1: 1k ohms
* R2: 1k ohms
* R3: 1k ohms
* R4: 470 ohms
* R5: 1k ohms
* R6: 1k ohms
* R7: 1k ohms
* R8: 1.5k ohms
* BC547 (x4)
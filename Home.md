The EDSAC computer had over thirty delay lines. The hardware peripheral air delay line shall be simulating the 72 bit accumulator since it is one of smaller lines.
This air delay line will send the 72 bits in 2 seconds due to the length of the tube which is small due to strength of the microphone.

---
Calculations: 
* The velocity of sound through air is 343m/s.
* If distance is 1m, total delay is 1/343 = 0.002915452s = 2.92ms.
* Delay per bit is 2.92*10^-3/72 = 0.000040492s = 40.5us = 1/24696 = 1/(24.7kHz)
* Frequency is 343/(1/72) = 343*72 = 24696 = 24.7kHz
---
Plan:

    Step 1: get clock working (DONE)
    Step 2: check Arduino can be used as counter (DONE)
    Step 3: discuss and research a revised design if not (NOT NEEDED)
    Step 4: build voltage tap (DONE)
    Step 5: set up microphone and speaker in a tube (3D print) (DONE)
    Step 5.5: Buy lm741s and voltage shifter (End of Thur 3rd Aug) (DONE)
    Step 6: make band pass filter (DONE)
    Step 7: build output amplifier (DONE)
    Step 8: test all so far works
    Step 9: build detection circuit & link to Arduino (DONE)
    Step 10: voltage shifter at input and output to FPGA
    Step 11: interface (don't know how, will start by looking at Hatim's code)
    Step 12: publish blog (by 12th)

---

There are some problems that will be faced:

* Reflections (leave tube open? experiment with the reflections)
* Interfacing (since doing once hardware done may get hardware wrong)
* V. loud
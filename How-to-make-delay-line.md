* Step 1: calculate the length of the tube needed and the maximum frequency of the pulse train
* Step 2: gather materials, see components page
* Step 3: program Arduino to emit a pulse at the maximum frequency
* Step 4: build the speaker circuit (want as close to a sine wave as possible)
* Step 5: check that microphone works, may need an amplifiction circuit
* Step 6: build the microphone detection circuit
* Step 7: program Arduino to read the output of the detection circuit
* Step 8: test the circuit by having a string of random pulses saved in the delay line and checking that they dont change
* Step 9: connect the Arduino up with a FPGA using an UART
* Step 10: program the FPGA to send the Arduino a string of bits, wait and then ask for them back in order
* Step 11: program the Arduino to wait until given a string of bits before starting
* Step 12: program the Arduino to pass the correct bit back to the FPGA when asked
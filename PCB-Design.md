# Temperature sensor (4 off minimum)
## LTC2983 
<https://www.digikey.com/product-detail/en/analog-devices-inc/LTC2983HLX-PBF/LTC2983HLX-PBF-ND/5872167>

~£40pu, max of 9 sensors. 48QFP package. 

## MAX31865 

~£4pu, single channel, 20pin SSOP or QFN


Raspberry Pi only has two normal SPI chip selects. Would need to use other GPIOs.  

# Pump control (3 off)

NFET pulling 12V through pump. 
Reverse EMF diode will be needed. 
3A max I. 
9A worst case. 

# Solid State Relay Control (2 off min for heaters, + 2 for fermenter temperature control)

Active high output needed between 3 and 32V (from memory). 
As 12V is on the board already, may as well use that. Could leave options in for changing voltage. 

# Isolated input/output (2 off each?)
Opto isolators for some future inputs (e.g. water level) and outputs (e.g. buzzer)

# PWM input 
For future flow sensor. 3 way connector - power, PWM in, GND. Isolated input? 
Is there a PWM input on the RPI?

# RPI Interfaces
1 i2c
1 spi w/ 2 cs
1 uart
19 GPIOs (not including the potential of the above pins being reused)

# Power
Can use 3v3 from RPI.
12V input for motors and SSRs
Would need to be >10A supply. 
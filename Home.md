Welcome to the Brakelight wiki!  
  
**Formula SAE Brake Light Guide Lines**    
T7.4 Brake Light  
  
T7.4.1 The car must be equipped with a red brake light. The brake light itself has to have a black background and a rectangular, triangular or near round shape with a minimum shining surface of at least 15cm². The brake light must be clearly visible from the rear in very bright sunlight. When LED lights are used without a diffuser, they may not be more than 20mm apart. If a single line of LEDs is used, the minimum length is 150mm.  
  
T7.4.2 This light must be mounted between the wheel centerline and driver‟s shoulder level vertically and approximately on vehicle centerline laterally.  
  
The rules are pretty simple. With the LED's we use, we'll have no problem getting them bright enough.  
  
.  
**Constructing the Brake Light**   
  
The voltage source will be 12 V.
We will be using 20 surface mount LED's and 4 surface mount Resistors.
There will be 5 LED's in series with with a resistor. We will then have 4 of these LED's and resistor combinations in parallel with each other.
You will need to pull up the data sheet for the LED to find out what its forward voltage is (i.e. the voltage needed for the LED to turn on and operate). You will use this value to calculate what resistance you will need for your brake light, but more on that later.
With so many LED's, the board is going to get kind of hot. To help with this, we need to add via to help with the heat dissipation. I would say about 4-5 vias should be fine.
.
Brake Light Parts
LED: http://www.mouser.com/Search/ProductDetail.aspx?R=XPEBRD-L1-0000-00601virtualkey57280000virtualkey941-XPEBRDL10000601

Resistor: http://www.mouser.com/Search/ProductDetail.aspx?R=35205R6JTvirtualkey20420000virtualkey279-35205R6JT
I am pretty sure the resistor footprint can be found in Eagle's library. They are 2512 resistors.

When you have finished your brake light designs, upload them to github on the Brake Light's home page. Make sure you have a silk screen that has the general format:
Formula SAE 2017
Chance Proctor
Break Light REV 0

It doesn't need to be exactly like this but It does need to be labeled with the team and year, your name, and what it is with a Revision Number.
# Buzz Clock

## Bill of Materials: 
* NeoPixel https://www.adafruit.com/products/1376
* ESP8266 https://www.adafruit.com/products/2471 
* Push button https://www.adafruit.com/products/1119 
* Capacitor http://www.microcenter.com/product/421813/MC10-0024_470UF_25V_Radial_Capacitor_-_2_Pack 

## About the code
We use TinyXML to parse the data retrieved from https://gtbuses.herokuapp.com/. The request format is "https://gtbuses.herokuapp.com/multiPredictions?stops=route|stopname". We have 60 pixels representing 20 buses at max. For each 3 pixels, the first pixel represents 1 minute before the bus arriving at the bus stop, the middle pixel representing the exact time the bus arrives, and the last pixel representing the waiting time that bus will stay at the bus stop.
We have 14 pin connected to NeoPixel and 15 pin connected to a push button. The push button is used to switch the bus route. Currently, we have trolley, tech square express and night bus. Each time the button is pushed, the request string will switch to another bus route. The code will retrieve the xml returned by the request and parse it to find the value after tag "minutes", which is the predicted arriving time of the bus. Then the code will find the tag "dirtag," which we use to count how many buses are displayed. Normally the clock will display the buses which will arrive at the stop within 60 minutes. However, when the closest bus to the stop is within 1 minute, the whole clock will turn to a countdown state for that specific bus, each pixel representing 1 second. 

## Component hookup

![](https://github.com/ID6763Fall2016/Transitnotifier_RedGuppy/blob/master/schematic.PNG)

![](https://github.com/ID6763Fall2016/Transitnotifier_RedGuppy/blob/master/pcb.PNG)

## Fabrication
In practice, we did not use the switch but wired the capacitor with the power source directly. The whole board is attached to the back of a wooden circle, and the NeoPixel is wrapped around another smaller foam core circle shape board and the foam core is attached to the back of the wooden circle as well.  

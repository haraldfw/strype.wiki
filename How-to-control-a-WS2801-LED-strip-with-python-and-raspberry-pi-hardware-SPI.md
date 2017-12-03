This article describes how I used the Adafruit_WS2801 python library to control a WS2801 LED strip through hardware SPI on a Raspberry Pi. I'm using a Raspberry Pi 3 Model B for this project.

# Wiring

For this example we'll be using spidev 0, 0. On this overview notice pins GPIO10 and GPIO11, these are the pins we'll be connecting to the led-strip's CI and SI inputs. 

![Raspberry pi BCM pins overview](https://pinout.xyz/resources/raspberry-pi-pinout.png)

We'll be connecting GPIO10 (SPI0_MOSI) to CI and GPIO11 (SPI0_SCLK) to SI on our strip. Remember to also connect GND on the strip to one of the Pi's ground-pins. 

Here's a crude wiring-diagram:

[[images/wiring.png]]

# Code

I'm using Python3.5 with the Adafruit WS2801 library to control the strip. Installation instructions of the library can be found [here](https://github.com/adafruit/Adafruit_Python_WS2801).

## Initializing the led-controller
Initializing the controller is as simple as calling on the WS2801's constructor-method with our SPI-ids and the amount of LEDs are on the strip. Mine has 160, so the initialization looks like this:
```python
import Adafruit_WS2801
from Adafruit_GPIO import SPI

leds = Adafruit_WS2801.WS2801Pixels(160, spi=SPI.SpiDev(0, 0))
```

## Setting colors
Setting a color is now as simple as calling on of the `set`-methods on all the indices you want to set and then calling `show()` afterwards.
```python
leds.clear()
for i in range(160):
    leds.set_pixel_rgb(i, 0, 255, 127)
leds.show()
```
This snippet sets all the leds to a single color.
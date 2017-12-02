This article describes how I used the Adafruit_WS2801 python library to control a WS2801 LED strip through hardware SPI on a Raspberry Pi.

# Wiring

## Choosing pins
For this example we'll be using spidev 0, 0. On this overview notice pins GPIO10 and GPIO11, these are the pins we'll be connecting to the led-strip's CK and SI inputs.

GPIO10 -> CI
GPIO11 -> SI


![Raspberry pi BCM pins overview](https://i.stack.imgur.com/gaU6t.png)

# Desk sensor

A Raspberry Pi Pico W on my desk reads its built-in temperature sensor once a minute and posts it to Adafruit IO. The home page reads the latest value and shows "Wenbo's desk right now: 22.4°C". No extra parts needed.

## Setup

1. Make a free Adafruit IO account. Create a feed called `desk-temp` and set its visibility to Public, so the website can read it without a key. Note your username and AIO key.
2. Flash MicroPython: hold BOOTSEL, plug the Pico in, and drag the Pico W `.uf2` from micropython.org onto the drive that shows up.
3. In `main.py`, fill in your Wi-Fi name and password and your Adafruit IO username and key. Don't commit the real key.
4. Copy `main.py` to the Pico with Thonny (Save as -> Raspberry Pi Pico -> `main.py`), then unplug and replug it. The LED stays on once it's connected, and readings show up on the feed within a minute.
5. In `assets/extras.js`, set
   `SENSOR_URL = "https://io.adafruit.com/api/v2/YOUR_USERNAME/feeds/desk-temp/data/last"`.

If the Pico has been off for more than 30 minutes, the site says the sensor is asleep and shows the last reading.

## Maybe later

- A BME280 for humidity and pressure
- A light sensor to tell if my desk lamp is on
- A button on the site that blinks an LED on my desk

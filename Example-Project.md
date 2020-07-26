# Example Project

In this project we will set up the electronics for our **Basil Box** hydroponic system. This will include:
1. Wiring 3 Mycelium-supported sensors and a status indicator LED
2. Coding the ESP8266 Sketch using the Arduino IDE
3. Connecting to CUSAPP

### Bill of Materials
```
1 Adafruit Feather HUZZAH with ESP8266
1 DHT22 Temperature + Humidity Sensor
1 SGP30 Air Quality Sensor
1 Water Level Sensor
1 NeoPixel RGB LED
1 Breadboard
14 Male-Male Wires
3 Male-Female Wires
```

## Adafruit Feather HUZZAH
1. Place the breadboard on the table such that the blue ground rail is at the top
2. Place the HUZZAH on the breadboard such that the RST pin is in spt B1 on the breadboard
3. Firmly push the HUZZAH into the breadboard
4. Use the Getting Started guide to set up your Arduino IDE
5. Open the ["Basic" example sketch](https://github.com/cusap/Mycelium8266/tree/master/examples/basic)
6. Save the sketch under a new name
7. Verify and Upload the sketch to ensure everything is working

## DHT22 Temperature + Humidity Sensor
1. Place the sensor in breadboard pins E27-E30
2. Connect the 10K Ohm Resistor from Pin 3 of the sensor (Breadboard Row 29) to the power rail
3. Connect the power and ground sensor pins to the power and ground rails
4. Connect Pin 3 of the sensor (Breadboard Row 29) to Pin 14 of the HUZZAH

## Coding

## IoT using CUSAPP 

## Conclusion
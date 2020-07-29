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

```
// Global
#include <DHT.h>
#define DHTTYPE DHT22
uint8_t DHTPin = 2;
DHT dht(DHTPin, DHTTYPE);

// Setup
pinMode(DHTPin, INPUT);
dht.begin();

mycel.attachAirHumidity(getHumidity, 40.0, 55.0);
mycel.attachAirTemperature(getAirTemperature, 60.0, 85.0);

// Loop

// Functions
float getHumidity()
{
    float humidity = dht.readHumidity();
    return humidity;
}

float getAirTemperature()
{
    float airTemp = dht.readTemperature();
    airTemp = airTemp * 1.8 + 32;
    return airTemp;
}
```

## SPG30 Gas Sensor
```
// Global
#include "Adafruit_SGP30.h"
Adafruit_SGP30 sgp;
int SPGcounter = 0;

// Setup
if (! sgp.begin()){
    Serial.println("Sensor not found :(");
    while (1);
  }

mycel.attachCO2(getCO2, 0.0, 1000.0); 

// Loop

// Functions
void setAbsoluteHumidity() 
{
    // approximation formula from Sensirion SGP30 Driver Integration chapter 3.15
    float temperature = dht.readTemperature();
    float humidity = dht.readHumidity();
    const float absoluteHumidity = 216.7f * ((humidity / 100.0f) * 6.112f * exp((17.62f * temperature) / (243.12f + temperature)) / (273.15f + temperature)); // [g/m^3]
    const uint32_t absoluteHumidityScaled = static_cast<uint32_t>(1000.0f * absoluteHumidity); // [mg/m^3]
    sgp.setHumidity(absoluteHumidityScaled);
    return;
}

void recalibrateSPG()
{
  uint16_t TVOC_base, eCO2_base;
    if (! sgp.getIAQBaseline(&eCO2_base, &TVOC_base)) {
      Serial.println("Failed to get baseline readings");
      return;
    }
    Serial.print("****Baseline values: eCO2: 0x"); Serial.print(eCO2_base, HEX);
    Serial.print(" & TVOC: 0x"); Serial.println(TVOC_base, HEX);
}

float getCO2()
{
  setAbsoluteHumidity();
  
    if (! sgp.IAQmeasure()) {
    Serial.println("C02 Measurement failed");
    return 0.0;
  }

  float CO2 = (float)sgp.eCO2;
  
  SPGcounter++;
    if (SPGcounter == 30) {
      SPGcounter = 0;
      recalibrateSPG();
    }

  return CO2;
}
```

## Liquid Level Sensor
```
// Global

// Setup
mycel.attachLiquidLevel(getLL, 0.0, 1024.0);

// Loop

// Functions
float getLL()
{
  return (float)analogRead(A0);
}
```

## NeoPixel Status Inidcator

```
// Global
#include <Adafruit_NeoPixel.h>
Adafruit_NeoPixel strip(1, 13, NEO_GRB + NEO_KHZ800);

// Setup
strip.begin();           // INITIALIZE NeoPixel strip object (REQUIRED)
strip.show();            // Turn OFF all pixels ASAP
strip.setBrightness(64);

mycel.attachIndicator(okfunc, warnfunc, errfunc);

// Loop

// Functions
void okfunc(){
//  Serial.println("All is okay");
  strip.setPixelColor(0, 0, 255, 0);
  strip.show();
}

void errfunc(){
  strip.setPixelColor(0, 255, 0, 0);
  strip.show();
}

void warnfunc(){
  strip.setPixelColor(0, 255, 220, 0);
  strip.show();
}

```

## IoT using CUSAPP 
1. Fill in the SSID and PASSWORD fields for your wifi network
2. Add the following code to your **setup()** function
```
mycel.connect();
```

## Conclusion
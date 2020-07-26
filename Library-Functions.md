# Library Functions

This is a list of the key functions of the library. The functions are separated into four categories.
1. Main - the core functions you will need to use the library
2. IoT - the set of functions you will need to communicate with the CUSAPP.
3. Sensors - the set of supported sensors and their corresponding functions.
4. Actuators - the set of supported actuators and their corresponding functions.

## 1. Main

### Mycelium()

### run()

### attachIndicator(void *okFunction, void *warnFunction, void *errorFunction)

## 2. IoT

### connect()

## 3. Sensors

### attachAirHumidity(float *readFunction, float low, float high)

### attachAirTemperature(float *readFunction, float low, float high)

### attachLiquidLevel(float *readFunction, float low, float high)

## 4. Actuators

### attachLights(void *onFunction, void *offFunction, vector<int> schedule)

 
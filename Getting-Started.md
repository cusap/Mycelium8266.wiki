# Getting Started

Below is everything you will need to get started. This library is the Mycelium8266 library so everything included is for breakout boards using the ESP8266 microcontrollers.

## Software Requirements
You can program your microcontroller using the [Arduino IDE](https://www.arduino.cc/en/Main/Software). 

After installing the Arduino IDE, you will need to add the ESP8266 board manager to your IDE. To do that:
1. Open the Arduino IDE
2. Go to **File > Preferences**
3. In the **Additional Boards Manager URLs** enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json`
4. Click the **Ok** button

## Installing the Library
After adding support for the ESP8266 boards, you will need to install the library. Use the following steps to install the library and its dependencies:

1. Go to the [Mycelium8266 Github](https://github.com/cusap/Mycelium8266)
2. Press the green **Code** button and select **Download ZIP**
3. Open the Arduino IDE
4. Go to **Sketch > Include Library > Add .ZIP Library...**
5. Select the Mycelium8266 ZIP Library downloaded from Github
6. Go **Sketch > Include Library > Manage Libraries...**
7. Search and Install `Arduino Json` by Benoit Blanchon
8. Search and Install `Google Cloud IoT Core JWT` by Vladimir Korukov
9. Search and Install `MQTT` by Joel Gaehwiler

## Conclusion
You're now ready to start using the library to grow your greens 💯 
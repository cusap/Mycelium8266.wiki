# Enabling IoT
Enabling IoT on Mycelium sends your sensor data to our IoT backend and our app, CUSAPP. On CUSAPP, you can monitor your hydroponic system. In future versions you will be able to toggle, control, and modify your system from the app. Enabling IoT is a two part process. The first step happens on CUSAPP and the second on your sketch inside of the Arduino IDE. 

### Cohorts
Enabling IoT is a freemium feature. Each system using the IoT features must register to a cohort. A **cohort** is a group that your system belongs to. Members within your cohort can share their systems with each other, join a cohort-specific social channel for sharing system pictures (upcoming feature), and share best growing practices (upcoming feature). There is a free, completely public, cohort open to everyone. To use this cohort use `General` in the cohort section of your app. You can also purchase a custom private cohort for your group. To get your own cohort: contact us at [hello@cusap.nyc](mailto:hello@cusap.nyc).

## Part One: CUSAPP
1. Download CUSAPP on either the [Apple App Store](https://testflight.apple.com/join/Cy5ayrWL) or the [Google Play Store](https://play.google.com/apps/testing/com.dhvanilshah.cusapp).
2. Sign Up or Login on CUSAPP
3. Press the **+** button on the top right corner
4. Enter your system name, cohort (see cohort section above), zipcode (important for time settings), and privacy setting.
5. Press the **CREATE** button
6. The system should appear on your home screen
7. **IMPORTANT**: You will receive an email on your account email with the system's config file titled `config.h`.

## Part Two: Arduino IDE
1. Place the `config.h` file from your email into your Arduino sketch folder
2. Place the [CloudIoT MQTT File](https://github.com/cusap/Mycelium8266/blob/master/examples/sensorsiot/esp8266_mqtt.h) titled `esp8266_mqtt.h` into your Arduino sketch folder
3. Open your sketch on the Arduino IDE
4. In the `config.h` file, replace the `ssid`, `password`, and `timezone` fields. For example:
```
// WIFI
const char *ssid = "MyHomeWifi";
const char *password = "HomeWifiPassword";
const int timezone = -4; //-4 for ET
```
5. Add the `connect()` library method into your `setup()` function. For example:
```
Mycelium mycel = Mycelium();

void setup()
{
    Serial.begin(115200);
    mycel.connect();
}
```
6. Flash your microcontroller and it your data will begin sending to CUSAPP every 5 minutes!
 

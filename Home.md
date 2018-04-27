Welcome to the AC_Control_Arduino_COMP11061 wiki!

Inroduction....

## Temperature Sensor
The AC control units needs to measure the temperature in the equipment and in the greenhouse. 
### Requirements
The temperature should meet follow requirements for the AC control:
* Temperature with a accuracy of +/-2 Degrees Celsius
* Inexpensive
* Easy to wire 
### Hardware implementation options
**Using Analog-Digital-Converter (ADC) & Thermistor** Temperature gets measured over ADC and a voltage divider with a thermistor and a resistor.
<br>**Advantage:** If a cable gets damaged (one of the two sensors needs to be wired at least to access the temperature of the other room) no danger of damaging the circuit since the resistor will limit the current if the wiring of the thermistor has a shortage. 
<br>**Disadvantages:** Sensor is not calibrated. More complex mathematics needed to calculate temperature value, this will consume more processor power.   

**Using DHT11 or DHT22 Sensor** This sensor measures temperature and humidity and needs only one digital pin for both values. The accuracy for the DHT11 is +/-2 Degree Celsius and for the DHT22 is +/-0,5 Degree Celsius.
<br>**Advantage:** Does measure temperature and humidity (needed for greenhouse) with only one data wire. Good availability and and highly used in maker community with a lot of libraries and tutorials. Sensor has been already calibrated calibrated.
<br>**Disadvantages:** The sensor needs power supply, therefore the risk of a shortage is possible if a cable gets damaged.  

**Final decision and justification:** Two DHT11 sensors will be used to measure the temperatures. Since the AC control will switch on and off the AC based on the temperature difference it will be a big advantage to trust on measurements of the same sensors. Calibrating a thermistor can lead to false measurements. Also the voltage noise of the complete system needs to be considered when using the ACD with a thermistor. For the greenhouse a DHT11 is best solution since temperature and humidity are available with one device. That is why we will choice a DHT11 for the greenhouse and to use same temperature sensors/systems for best comparability for vales we will also use a DHT11 for the equipment room. If we later need higher accuracy we can easily replace the DHT11 with a DHT22.

### Schematics/Pin mapping DHT11
We need to supply the DHT11 with power and we will connect the data pin to 33 and 32 of the Sparkfun ESP 32 Thing. Be careful and check twice since breakout boards (DHT11) can have different pin order. We can use a breadboard or solder the pins together using a wire:
<br><br>Greenhouse sensor:

| Sparkfun ESP32 Thing  | DHT11 Breakout Board |
| ------------- | ------------- |
| PIN 32  | Data  |
| GND(any)  | Ground  |
| 3V3(any)  | VCC  |

Equipment room sensor:

| Sparkfun ESP32 Thing  | DHT11 Breakout Board |
| ------------- | ------------- |
| PIN 33  | Data  |
| GND(any)  | Ground  |
| 3V3(any)  | VCC  |

![DHT11lib3](http://www.kreuzer-landshut.de/esp32pin)
![DHT11lib3](http://www.kreuzer-landshut.de/DHT11pin)


### Preparing Arduino IDE / adding Libraries
We need to include a library in order to use the DHT11 within the Arduino IDE. Following steps are showing how to do this easily (if a person is familiar with github commands you can of course use the command line to include the library, for low barrier access use this howto): 
<br><br>
1. Donwload zip file from here: [DHT-sensor-library-master.zip](https://github.com/adafruit/DHT-sensor-library/archive/master.zip)<br>
2. Unpack the .zip file with to any location on your PC<br>
3. Browse to the "libraries" folder of your Arduino IDE. This folder is usually located in the program folder of the Arduino IDE. For Windows 10 it is usually to find under this path:<br>
```C:\Program Files (x86)\Arduino\libraries```<br>
4. Create a new Folder named "DHT":<br>
```C:\Program Files (x86)\Arduino\libraries\DHT```<br>
5. Copy and paste all files from the unpacked .zip file form step 2 in the "DHT" folder created in step 4:<br>
![DHTlibrary](http://www.kreuzer-landshut.de/DHT11library)<br>
6. Open the Arduino IDE and go to Sketch>IncludeLibrary>Manage Libraries. We need to add the "Adafruit Unified Sensor" by Adafruit in addition to the library file of the DHT11:
![DHTlib2](http://www.kreuzer-landshut.de/DHT11library2)
We need to add the "Adafruit Unified Sensor" by Adafruit in addition to the library file of the DHT11:
![DHT11lib3](http://www.kreuzer-landshut.de/DHT11library3)
7. Now we can use the DHT in out Sketch.

### Configuration code
First include the library by:
```C++
#include <DHT.h>
```
Next we define the data pin (ESP PIN 32) with "#define DHT_PIN_GREENHOUSE 32" for the greenhouse sensor. We are using a DHT11 so wee need to make this clear by "#define DHTTYPE DHT11". Now we can create a new sensor object by "DHT dhtSensorGreenhouse(DHT_PIN_GREENHOUSE, DHTTYPE);".

```C++
#define DHT_PIN_GREENHOUSE 32
#define DHTTYPE DHT11
DHT dhtSensorGreenhouse(DHT_PIN_GREENHOUSE, DHTTYPE);
```
We will do the same for the equipment room sensor. The only difference is that we will now use PIN 33 of the ESP32 to connect the data pin of the DHT11. Since "DHTTYPE" is already defined we do not to define it again in order to use it.
```C++
#define DHT_PIN_EQUIPMENT 33
DHT dhtSensorEquipment(DHT_PIN_EQUIPMENT, DHTTYPE);
```
In the "void setup()" method we need to start the sensor by:
```C++
dhtSensorGreenhouse.begin();
dhtSensorEquipment.begin();
```
Now we can measure temperature and humidity with following commands:
```C++
float tempratureDHTGreenhouse;
float humidityDHTGreenhouse;
float tempratureDHTEquipment;

tempratureDHTGreenhouse = dhtSensorGreenhouse.readTemperature();
humidityDHTGreenhouse = dhtSensorGreenhouse.readHumidity();
tempratureDHTEquipment = dhtSensorEquipment.readTemperature();
```
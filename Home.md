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

### Schematics/Wiring DHT11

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
![DHT library](<iframe src="https://onedrive.live.com/embed?cid=44ED691E0420E709&resid=44ED691E0420E709%215810&authkey=AK4ueFdsV-VoXsY" width="165" height="128" frameborder="0" scrolling="no"></iframe>)
<iframe src="https://onedrive.live.com/embed?cid=44ED691E0420E709&resid=44ED691E0420E709%215810&authkey=AK4ueFdsV-VoXsY" width="165" height="128" frameborder="0" scrolling="no"></iframe>

kalsdkajskal
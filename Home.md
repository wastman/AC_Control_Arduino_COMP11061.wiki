## Index
[Introduction AC control system](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#introduction-ac-control-system)
<br>
[Video demonstration AC control system](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#video-demonstration-ac-control-system)
<br>
[IoT sensor node hardware platform](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#iot-sensor-node-hardware-platform)
<br>
[Control Outputs (LEDs) for AC](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#control-outputs-leds-for-ac)
<br>
[Temperature sensor](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#temperature-sensor)
<br>
[RFID sensor](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#rfid-sensor)
<br>
[Receiving and sending data to a broker by Wlan](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#receiving-and-sending-data-to-a-broker-by-wlan)
<br>
[Hardware timer interrupt and heating/cooling logic](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki#hardware-timer-interrupt-and-heatingcooling-logic)

## Introduction AC control system

This project is about building an air condition (AC) control system. The project is divided in two parts:
* [IoT sensor node, ESP32 based (current wiki)](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki) 
* [Raspberry Pi with NodeRed](https://github.com/wastman/AC_Control_NodeRed_Flow_COMP11061/wiki)

The system has the following aims:
1. Record the temperature/pressure in the growing area.
2. Record the temperature in the equipment room.
3. Record entry to the equipment room.
4. If the temperature difference is more than 2˚centigrade, then either heating or cooling of the equipment room is performed.
5. Report and record the results to a suitable IoT management system.
6. The IoT management system (Dashboard) shows the status of the air conditioning system and can remotely override the POC hardware

## Video demonstration AC control system
Video part 1: <br>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=uF1wu88RrfY" target="_blank"><img src="http://img.youtube.com/vi/uF1wu88RrfY/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>
<br>
Video part 2: <br>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=o497eGAGmxk" target="_blank"><img src="http://img.youtube.com/vi/o497eGAGmxk/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

## IoT sensor node hardware platform
In order to meet the requirements we need a hardware platform which is able to:
### Requirements
* Connect to a Wlan or LAN
* Process sensor data
### Hardware implementation options
**Using Arduino UNO and a ESP8266 Module** Arduino UNO will manage the sensor data and send it via UART to a ESP8266 board which will connect to the LAN via a Wlan connection.
<br>**Advantage:** Relatively cheap. Availability of hardware and software tutorials. 
<br>**Disadvantages:** We need to connect both boards and take care of the level shift between 5 volt of the Arduino board and the 3.3 volt ESP8266 board.  

**Using single ESP8266 e.g. WeMos D1** Processing sensor data and Wlan connection will be handled by the ESP8266 chip. 
<br>**Advantage:** Cheap. Availability of hardware and software tutorials. 
<br>**Disadvantages:** Available pins are limited. Only one processor core available for Wlan and processing data has been reported to lead to problems with ISRs (Interrupt Service Routines).

**Using ESP32 e.g. Sparkfun ESP32 Thing** Processing sensor data and Wlan connection will be handled by the ESP32 chip. 
<br>**Advantage:** Cheap. Availability of hardware and software tutorials. Having more available pins than ESP8266. 14bit instead of 12bit ACD. Two processor cores for better performance.  
**Disadvantages:** A bit more expensive than the ESP8266.

**Final decision and justification:** The Sparkfun ESP32 Thing with the ESP32 will be used to realize this project. It has most pins available and it has a fully integrated Wlan module. The project AC control will maybe get an LCD panel and more sensors later. With the ESP32 more pins will be available for later extensions. The ESP32 is as well documented as the ESP8266 and most libraries can be used from the Arduino IDE. It is just a bit more expensive, but offers the most pins and performances, and is also very compact.

### Schematics/pin mapping Sparkfun ESP 32 Thing
![Image](http://www.kreuzer-landshut.de/esp32pin)

### Installing Arduino IDE with Sparkfun ESP32 Thing support
We will now install the Arduino software/IDE on a Windows 10 PC with support for the ESP32.

1. Download and install the latest Arduino software (IDE) from [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)
2. Download and install Python 2.X.XX software from [https://www.python.org/downloads/](https://www.python.org/downloads/) Follow the installation like shown in the screenshots:<br>
![Image](http://www.kreuzer-landshut.de/p1)
![Image](http://www.kreuzer-landshut.de/p2)
![Image](http://www.kreuzer-landshut.de/p3)
![Image](http://www.kreuzer-landshut.de/p4)
![Image](http://www.kreuzer-landshut.de/p5)
<br>

#### Preparing Arduino IDE / adding libraries (ESP32)
We need to include a library in order to use the ESP32 within the Arduino IDE. The following steps show how to do this easily (if a person is familiar with github commands you can of course use the command line to include the library, for low barrier access use this howto): 
<br><br>

1. Donwload zip file from here: [https://github.com/espressif/arduino-esp32/archive/master.zip](https://github.com/espressif/arduino-esp32/archive/master.zip)
2. Unpack the .zip file to any location on your PC
3. Browse to the "hardware" folder of your Arduino IDE. This folder is usually located in the program folder of the Arduino IDE. For Windows 10 users it is usually possible to find under this path:
`C:\Program Files (x86)\Arduino\libraries`
4. Create a new folder named "espressif" and create another folder in this folder named "esp32":
`C:\Program Files (x86)\Arduino\hardware\espressif\esp32`
5. Copy and paste all files from the unpacked .zip file from step 2 in the "esp32" folder created in step 4. You need to have administrator permissions:<br>
![Image](http://www.kreuzer-landshut.de/i1)
![Image](http://www.kreuzer-landshut.de/i2)
6. Browse to the folder `..\esp32\tools` and double click "get.exe" in order to run the file. Make sure to run it with administrator rights. 
![Image](http://www.kreuzer-landshut.de/i3)
6. The following window will pop up, after the window closes again we need to restart the PC and the Arduino IDE installation is ready to use with an ESP32.
![Image](http://www.kreuzer-landshut.de/i4)
7. Go in the menu to "Tools>Board" and choose "SparkFun ESP32 Thing"
8. Last step: Choose the right port under "Tools>Port". You can check the port of your board in the device manager.

## Control Outputs (LEDs) for AC
A red and blue LED will indicate if the AC is cooling or heating. The same outputs will be used to drive the relay for switching the AC on/off cooling/heating. This will be connected by the technicians of the AC.

### Requirements
* Indication of COOLING / HEATING

### Hardware implementation options
Using pins and LEDs with resistors. In this project we can use a breakout board with a RGB LED and pre-installed resistors.<br>
**Final decision and justification:** The easiest is to use the breakout board with the pre-soldered resistors and therefore we will prefer it over single LEDs plus a resistor. 

### Schematics/pin mapping RGB LED
We need to connect the red and blue LED (red indicates heating, blue indicates cooling) to the Sparkfun ESP 32 Thing. In addition ground needs to be connected. Be careful and check twice since breakout boards (DHT11) can have different pin layouts. We can use a breadboard or solder the pins together using a wire (better option):

| Sparkfun ESP32 Thing  | RGB LED Breakout |
| ------------- | ------------- |
| PIN 25  | Blue LED Anode  |
| PIN 26  | Red LED Anode  |
| GND(any)  | Cathode of both LEDs  |

[Pin mapping Sparkfun ESP 32 Thing](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki/Home/_edit#schematicspin-mapping-sparkfun-esp-32-thing)

![DHT11lib3](http://www.kreuzer-landshut.de/rgb2)

### Code
We need to define the pins for the LEDs. To make the code more readable, names will be assigned. Pin 25 for the blue LED and pin 26 for the red LED:

```C++
#define COOL_AC_BLUE_LED 25
#define HEAT_AC_RED_LED 26
```
Both pins need to be defined as outputs:
```C++
pinMode(COOL_AC_BLUE_LED, OUTPUT);
pinMode(HEAT_AC_RED_LED, OUTPUT);
```
We can now switch the LEDs on and off as follows:
```C++
digitalWrite(HEAT_AC_RED_LED, HIGH);//switching the red LED on
digitalWrite(HEAT_AC_RED_LED, LOW);//switching the red LED off
digitalWrite(HEAT_AC_BLUE_LED, HIGH);//switching the blue LED on
digitalWrite(HEAT_AC_BLUE_LED, LOW);//switching the blue LED off
```
Since the AC will be connected to these outputs also the AC will switch on/off the cooling/heating.

## Temperature sensor
The AC control unit needs 2 sensors in order to measure the temperature in the equipment room and in the greenhouse. 
### Requirements
The temperature sensor should meet the following requirements for the AC control:
* Temperature with an accuracy of +/-2 cegrees Celsius
* Inexpensive
* Easy to wire 
### Hardware implementation options
**Using Analog-Digital-Converter (ADC) & Thermistor** Temperature gets measured over ADC and a voltage divider with a thermistor and a resistor.
<br>**Advantage:** If a cable gets damaged (one of the two sensors needs to be wired at least in order to access the temperature of the other room), there is no danger of damaging the circuit since the resistor will limit the current if the wiring of the thermistor has a shortage. 
<br>**Disadvantages:** Sensor is not calibrated. More complex mathematics needed to calculate temperature value, this will consume more processor power.   

**Using DHT11 or DHT22 sensor** This sensor measures temperature and humidity and needs only one digital pin for both values. The accuracy for the DHT11 is +/-2 degree Celsius and for the DHT22 it is +/-0,5 degree Celsius.
<br>**Advantages:** Measures temperature and humidity (needed for greenhouse) with only one data wire. Good availability and highly used in maker community with a lot of libraries and tutorials. Sensor is already calibrated.
<br>**Disadvantages:** The sensor needs power supply, therefore there is a risk of a shortage if a cable gets damaged.  

**Final decision and justification:** Two DHT11 sensors will be used to measure the temperatures. Since the AC control will switch on and off the AC based on the temperature difference, it is an advantage to trust on measurements of the same sensor series. Calibrating a thermistor can lead to false measurements. Also the voltage noise of the complete system needs to be considered when using the ACD with a thermistor. For the greenhouse a DHT11 is the best solution since temperature and humidity are available in one device. This is why we will choose a DHT11 for the greenhouse. To be able to determine the temperature difference in the best way, we will also use the same temperature sensors/systems for the equipment room. For higher accuracy we can easily replace the DHT11 with a DHT22 if needed.

### Schematics/pin mapping DHT11
We need to supply the DHT11 with power. We also need to connect the data pin to 33 (sensor 1) and 32 (sensor 2) of the Sparkfun ESP 32 Thing. Be careful and check twice since breakout boards (DHT11) can have different pin layouts. We can use a breadboard or solder the pins together using a wire (better option):
<br><br>Greenhouse sensor:

| Sparkfun ESP32 Thing  | DHT11 Breakout Board |
| ------------- | ------------- |
| PIN 32  | Data  |
| GND(any)  | Ground  |
| 3V3(any)  | VCC  |

[Pin mapping Sparkfun ESP 32 Thing](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki/Home/_edit#schematicspin-mapping-sparkfun-esp-32-thing)

Equipment room sensor:

| Sparkfun ESP32 Thing  | DHT11 Breakout Board |
| ------------- | ------------- |
| PIN 33  | Data  |
| GND(any)  | Ground  |
| 3V3(any)  | VCC  |

[Pin mapping Sparkfun ESP 32 Thing](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki/Home/_edit#schematicspin-mapping-sparkfun-esp-32-thing)

![DHT11lib3](http://www.kreuzer-landshut.de/DHT11pin)


### Preparing Arduino IDE / adding libraries (DHT11)
We need to include a library in order to use the DHT11 within the Arduino IDE. The following steps show how to do this easily (if a person is familiar with github commands you can of course use the command line to include the library, for low barrier access use this howto): 
<br><br>
1. Donwload zip file from here: [DHT-sensor-library-master.zip](https://github.com/adafruit/DHT-sensor-library/archive/master.zip)
2. Unpack the .zip file to any location on your PC
3. Browse to the "libraries" folder of your Arduino IDE. This folder is usually located in the program folder of the Arduino IDE. For Windows 10 users it is usually possible to find under this path:
```C:\Program Files (x86)\Arduino\libraries```
4. Create a new folder named "DHT":
```C:\Program Files (x86)\Arduino\libraries\DHT```
5. Copy and paste all files from the unpacked .zip file from step 2 in the "DHT" folder created in step 4:<br>
![DHTlibrary](http://www.kreuzer-landshut.de/DHT11library)
6. Open the Arduino IDE and go to Sketch>IncludeLibrary>Manage Libraries.
![DHTlib2](http://www.kreuzer-landshut.de/DHT11library2)
We need to add the "Adafruit Unified Sensor" by Adafruit in addition to the library file of the DHT11:
![DHT11lib3](http://www.kreuzer-landshut.de/DHT11library3)
7. Now, we can use the DHT in our sketch.

### Code
First include the library by:
```C++
#include <DHT.h>
```
Next we define the data pin (ESP32 PIN 32) with `#define DHT_PIN_GREENHOUSE 32` for the greenhouse sensor. We are using a DHT11 so we need to make this clear by `#define DHTTYPE DHT11`. Now we can create a new sensor object by `DHT dhtSensorGreenhouse(DHT_PIN_GREENHOUSE, DHTTYPE);`.

```C++
#define DHT_PIN_GREENHOUSE 32
#define DHTTYPE DHT11
DHT dhtSensorGreenhouse(DHT_PIN_GREENHOUSE, DHTTYPE);
```
We will do the same for the equipment room sensor. The only difference is that we will now use PIN 33 of the ESP32 to connect the data pin of the DHT11. Since "DHTTYPE" is already defined we do not need to define it again in order to use it.
```C++
#define DHT_PIN_EQUIPMENT 33
DHT dhtSensorEquipment(DHT_PIN_EQUIPMENT, DHTTYPE);
```
In the `void setup()` method we need to start the sensor by:
```C++
dhtSensorGreenhouse.begin();
dhtSensorEquipment.begin();
```
Now we can measure temperature and humidity with the following commands:
```C++
float tempratureDHTGreenhouse;
float humidityDHTGreenhouse;
float tempratureDHTEquipment;

tempratureDHTGreenhouse = dhtSensorGreenhouse.readTemperature();
humidityDHTGreenhouse = dhtSensorGreenhouse.readHumidity();
tempratureDHTEquipment = dhtSensorEquipment.readTemperature();
```

## RFID sensor
The AC control unit needs a RFID scanner access control of the equipment room. 
### Requirements
The temperature sensor should meet the following requirements for the AC control:
* Reading RFID cards
* Inexpensive
* Easy to wire and compatible with Arduino IDE and ESP32
### Hardware implementation options
**RFID-RC522 module** This module is connected via SPI by default. Serial interface is also possible.  
<br>**Advantages:** Easy to use and highly available. Libraries and example for Arduino available.  
<br>**Disadvantages:** By using SPI a relatively high amount of pins needs to be used    

**Final decision and justification:** A RFID-RC522 module is chosen since, compared to other RFID scanner modules it is inexpensive and highly available. It is widely used by the community and therefore has a lot of tutorials and examples. 

### Schematics/pin mapping RFID-RC522 module
We need to supply the RFID-RC522 module with power. We also need to connect the SPI pins with the Sparkfun ESP 32 Thing. Be careful and check twice since breakout boards (RFID-RC522) can have different pin layouts. We can use a breadboard or solder the pins together using a wire (better option):

| Sparkfun ESP32 Thing  | RFID-RC522 module |
| ------------- | ------------- |
| PIN 18  | SCK  |
| PIN 19  | MISO  |
| PIN 23  | MOSI  |
| PIN 5  | SS  |
| PIN 22  | RST  |
| GND(any)  | Ground  |
| 3V3(any)  | VCC  |

[Pin mapping Sparkfun ESP 32 Thing](https://github.com/wastman/AC_Control_Arduino_COMP11061/wiki/Home/_edit#schematicspin-mapping-sparkfun-esp-32-thing)

![DHT11lib3](http://www.kreuzer-landshut.de/rfidpin2)
### Preparing Arduino IDE / adding libraries (MFRC522)
We need to include a library in order to use the DHT11 within the Arduino IDE. The following steps show how to do this:
<br><br>
1. Open the Arduino IDE and go to Sketch>IncludeLibrary>Manage Libraries.
![DHTlib2](http://www.kreuzer-landshut.de/DHT11library2)
![rfidlib](http://www.kreuzer-landshut.de/rfidlib)
2. Now, we can use the DHT in our sketch.
### Code
First include the library by:
```C++
#include <SPI.h>
#include <MFRC522.h>
```
Next we define the data pins:
```C++
#define RST_PIN 22
#define SS_PIN 5
MFRC522 rfidSensor(SS_PIN, RST_PIN);
```
In the "void setup()" method we need to initialize the SPI and sensor by:
```C++
SPI.begin();//start SPI for RFID sensor
rfidSensor.PCD_Init();//initial RFID Sensor
```
Now we can scan RFID tags by using the following lines in the main loop:
```C++
CheckForRFIDCard();
```
In the following `CheckForRFIDCard();` gets explained:
```C++
void CheckForRFIDCard(){
uint32_t rfidID;
String rfidIDString;
if (rfidSensor.PICC_IsNewCardPresent() && rfidSensor.PICC_ReadCardSerial() ) {
rfidID = (uint32_t) rfidSensor.uid.uidByte[0] << 24;
rfidID |= (uint32_t) rfidSensor.uid.uidByte[1] << 16;
rfidID |= (uint32_t) rfidSensor.uid.uidByte[2] << 8;
rfidID |= (uint32_t) rfidSensor.uid.uidByte[3]; 
rfidSensor.PICC_HaltA();
rfidIDString = String(rfidID, DEC);
Serial.print("RFID scanned: ");
Serial.println(rfidIDString);
rfidIDString.toCharArray(msg, rfidIDString.length()+1); 
client.publish("AcControl/Status/RFID", msg);
 } 
}
```
* `rfidSensor.PICC_IsNewCardPresent()` returns true if a new card is present. `rfidSensor.PICC_ReadCardSerial()` returns true if a new card has been read.
* If both function are returning true the ID of the card will be read to `rfidID` integer by `rfidID = (uint32_t) rfidSensor.uid.uidByte[0] << 24;`,`rfidID |= (uint32_t) rfidSensor.uid.uidByte[1] << 16;`,`rfidID |= (uint32_t) rfidSensor.uid.uidByte[2] << 8;`,`rfidID |= (uint32_t) rfidSensor.uid.uidByte[3];`.
* `rfidSensor.PICC_HaltA();` will prevent the RFID scanner to multiple times read a card while it is in receiving range.
* `Serial.print("RFID scanned: ");` and `Serial.println(rfidIDString);` are sending the RFID ID to the Debug UART.
* `rfidIDString.toCharArray(msg, rfidIDString.length()+1);` is filling the `msg` in the right format for sending it via `client.publish("AcControl/Status/RFID", msg);`
* The ID of the RFID card can be received under the topic "AcControl/Status/RFID" within the MQTT server environment.

## Receiving and sending data to a broker by Wlan

1. We need to add the libraries for the Wlan and MQTT support. Donwload zip file from here: [https://github.com/knolleary/pubsubclient/archive/master.zip](https://github.com/knolleary/pubsubclient/archive/master.zip)
2. Unpack the .zip file to any location on your PC
3. Browse to the "libraries" folder of your Arduino IDE. This folder is usually located in the program folder of the Arduino IDE. For Windows 10 users it is usually possible to find under this path:
```C:\Program Files (x86)\Arduino\libraries```
4. Create a new Folder named "pubsubclient":
```C:\Program Files (x86)\Arduino\libraries\pubsubclient```
5. Copy and paste all files from the unpacked .zip file from step 2 in the "pubsubclient" folder created in step 4:<br>
![DHTlibrary](http://www.kreuzer-landshut.de/w1)
### Code
First include the library by:
```C++
#include <WiFi.h>
#include <PubSubClient.h>
```
We need to define the Wlan connection. Therefore we need the password and the name (ssid) of the network.
```C++
const char* ssid = "WlanWastman";
const char* password = "kreuzer1908";
const char* mqtt_server = "192.168.178.233";
WiFiClient espClient;
PubSubClient client(espClient);
```
In order to connect the ESP32 we need to start the Wlan connection and the MQTT server:
```C++
//connecting with wifi
wificonnect();
//connecting with mqtt
client.setServer(mqtt_server, 1883);//MQTT server with IPaddress,port
client.setCallback(receivedCallback);//receivedCallback function invoked client received subscribed topic
mqttconnect();
```
In the `void loop()` we check if the Wlan connection and the MQTT server connection are online. If not, the ESP32 will try to reconnect:
```C++
//reconnect wifi if not connected
if (WiFi.status() != WL_CONNECTED){
  wificonnect();
}
//reconnect mqtt if not connected
if (!client.connected()) {
  mqttconnect();
}
```
To receive messages we need to integrate the following in the main loop:
```C++
//Check for mqtt msg
client.loop();
```
When a message gets received the `void receivedCallback` method will be called. Depending on the number received, the if statement will set the modus of the AC control (auto,off,heat,cool). In `void mqttconnect()` the topic subscription has been set to "AcControl/Mode" by `client.subscribe(MODE_TOPIC);` and `#define MODE_TOPIC    "AcControl/Mode"`.
```C++
//receiving mqtt msg
void receivedCallback(char* topic, byte* payload, unsigned int length) {
  String recMsg = "";
  Serial.print("Message received: ");
  Serial.println(topic);

//msg receiving
  for (int i = 0; i < length; i++) {
    recMsg = recMsg + (char)payload[i];
  }

if ((char)payload[0] == '1'){
modeAcControl=AUTO;
Serial.print("Mode: AUTO");
}else if ((char)payload[0] == '2'){
modeAcControl=HEAT;
Serial.print("Mode: HEAT");
}else if ((char)payload[0] == '3'){
modeAcControl=COOL;
Serial.print("Mode: COOL");
}else if ((char)payload[0] == '4'){
modeAcControl=OFF;
Serial.print("Mode: OFF");
}else{
Serial.print("this is no valid command: ");
Serial.print(recMsg);
}
  Serial.println();
} 
```
Now that we can receive messages we also need to send data. We can do this e.g. by:
```C++
client.publish("AcControl/Status/Mode", "AUTO");
```
With the statement `client.publish` and handling over the topic and message, we are sending "AUTO" under the topic "AcControl/Status/Mode".

## Hardware timer interrupt and heating/cooling logic
We will use a hardware timer set to a 1 second interval in order to perform every second:
* Measuring temperature and humidity
* Processing received data/commands 
* Comparing the temperature and depending on the current mode switch on/off the AC
### Set up timer
In order to use the hardware timer we need to set it up to run a ISR (Interrupt Service Routine).
```C++
//update timer interrupt (1s)
hw_timer_t * updateTimer = NULL;
updateTimer = timerBegin(0,80,true);
timerAttachInterrupt(updateTimer, &UpdateTimerInterrupt, true);
timerAlarmWrite(updateTimer,1000000, true);
timerAlarmEnable(updateTimer);
```
The processor speed of 80 MHz will be divided by 80. After 1,000,000 periods a timer interrupt ISR will be executed:
```C++
void UpdateTimerInterrupt(){
updateMeasurement = true;
}
```
This will cause that in the main loop the following statement gets true and `UpdateMeasurement()` will be executed
```C++
if (updateMeasurement == true){
  UpdateMeasurement();
}
```
Since the `UpdateMeasurement()` is a method with many statements, it should not be within an ISR. This is why it is done over the main loop in order to not block the ESP32 too long within an ISR. `UpdateMeasurement()` will update all sensor measurements and decides depending on the mode if the AC gets switched on or off. It also sends data back to the MQTT server to report the current status of the AC control. If a sensor ERROR is recognized, the method will report this and skip to the end. Within 1 second the next try will be performed and therefore it should not be a problem for the system.  
```C++
void UpdateMeasurement() {
float tempratureDHTGreenhouse;
float humidityDHTGreenhouse;
float tempratureDHTEquipment;

//getting greenhouse values (temp,hum) 
tempratureDHTGreenhouse = dhtSensorGreenhouse.readTemperature();
humidityDHTGreenhouse = dhtSensorGreenhouse.readHumidity();

//getting greenhouse value (temp)
tempratureDHTEquipment = dhtSensorEquipment.readTemperature();

if (isnan(tempratureDHTGreenhouse) || isnan(humidityDHTGreenhouse) || isnan(tempratureDHTEquipment)){
Serial.println("Sensor Error");
client.publish("AcControl/Status/Sensor", "ERROR");
} else {
client.publish("AcControl/Status/Sensor", "ONLINE");

//Sending mqtt
snprintf (msg, 20, "%lf", tempratureDHTGreenhouse);
client.publish("AcControl/Status/TempratureGreenhouse", msg);

snprintf (msg, 20, "%lf", humidityDHTGreenhouse);
client.publish("AcControl/Status/HumidityGreenhouse", msg);

snprintf (msg, 20, "%lf", tempratureDHTEquipment);
client.publish("AcControl/Status/TempratureEquipmentroom", msg);

Serial.print("Greenhouse ");
Serial.print(tempratureDHTGreenhouse); 
Serial.print(" ");
Serial.print(humidityDHTGreenhouse);
Serial.print(" Equipment "); 
Serial.print(tempratureDHTEquipment);

switch (modeAcControl){ 
  case AUTO:
    Serial.print(" Mode:Auto ");
    client.publish("AcControl/Status/Mode", "AUTO");
    if ( tempratureDHTGreenhouse < tempratureDHTEquipment-2){
      digitalWrite(COOL_AC_BLUE_LED, HIGH);
      digitalWrite(HEAT_AC_RED_LED, LOW);
      client.publish("AcControl/Status/Heat", "OFF");
      client.publish("AcControl/Status/Cool", "ON");
      Serial.println("Heat:OFF Cool:ON");
  } else if ( tempratureDHTGreenhouse > tempratureDHTEquipment+2){
      digitalWrite(HEAT_AC_RED_LED, HIGH);
      digitalWrite(COOL_AC_BLUE_LED, LOW);
      client.publish("AcControl/Status/Heat", "ON");
      client.publish("AcControl/Status/Cool", "OFF");
      Serial.println("Heat:ON Cool:OFF");
  } else {
      digitalWrite(HEAT_AC_RED_LED, LOW);
      digitalWrite(COOL_AC_BLUE_LED, LOW);
      client.publish("AcControl/Status/Heat", "OFF");
      client.publish("AcControl/Status/Cool", "OFF");
      Serial.println("Heat:OFF Cool:OFF");
   }
  break;
  case HEAT:
    Serial.print(" Mode:Heat ");
    client.publish("AcControl/Status/Mode", "HEAT");
    digitalWrite(HEAT_AC_RED_LED, HIGH);
    digitalWrite(COOL_AC_BLUE_LED, LOW);
    client.publish("AcControl/Status/Heat", "ON");
    client.publish("AcControl/Status/Cool", "OFF");
    Serial.println("Heat:ON Cool:OFF");
  break;
  case COOL:
    Serial.print(" Mode:Cool ");
    client.publish("AcControl/Status/Mode", "COOL");
    digitalWrite(COOL_AC_BLUE_LED, HIGH);
    digitalWrite(HEAT_AC_RED_LED, LOW);
    client.publish("AcControl/Status/Heat", "OFF");
    client.publish("AcControl/Status/Cool", "ON");
    Serial.println("Heat:OFF Cool:ON");
  break;
  case OFF:
    Serial.print(" Mode:Off ");
    client.publish("AcControl/Status/Mode", "OFF");
    digitalWrite(COOL_AC_BLUE_LED, LOW);
    digitalWrite(HEAT_AC_RED_LED, LOW);
    client.publish("AcControl/Status/Heat", "OFF");
    client.publish("AcControl/Status/Cool", "OFF");
    Serial.println("Heat:OFF Cool:OFF");
  break;
}
}
updateMeasurement = false;
}
```
Now we are all set to install the system in a real environment.
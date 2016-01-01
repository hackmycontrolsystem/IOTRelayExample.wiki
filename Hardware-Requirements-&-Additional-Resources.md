The following equipment was leveraged during development:
* Sainsmart Arduino Mega 2560
* Funduino Keyes K853518 Photosensitive sensor
* Digital Loggers, Inc IOT Relay (IOTRELAY.com)
* SainSmart 12V 1A Power Supply Adapter (Optional)
* Arduino Sketch 1.6.5
* Jumper wires

Wiring:
* Connect wire from Arduino pin 52 to positive (+) terminal on IOT relay.
* Connect an Arduino ground to negative (-) terminal on IOT relay.
* Connect 5V (red wire) and second ground (black wire) to Keyes K853518 LDR Module.
* Connect Arduino pin A0 to third Keyes module wire (yellow).

Helpful Online Resources:
* http://static.cactus.io/downloads/code/keyes-k853518/Keyes_K853518_Sketch.txt
* http://static.cactus.io/img/hookups/arduino/hookup-arduino-to-keyes-k85318-sensor.jpg
* https://www.arduino.cc/en/Serial/Begin
* https://www.arduino.cc/en/Reference/Delay
* https://www.youtube.com/watch?v=YyWmLHGED6M

Notes:
* Does not require an external 5v power source, USB power is adequate.
* Serial connection (9600 baud rate)
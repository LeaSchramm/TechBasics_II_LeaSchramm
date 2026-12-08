WEEK 8 ! ( already)


Possible Project Pitch Ideas:
-	Plant watering
-	Code system for doors
-	Sensible trashbin
-	Solar tracking (https://projecthub.arduino.cc/josue_galindo/automatic-solar-tracking-system-d8d307?_gl=1*1hngttf*_up*MQ..*_ga*MjA2NDY4NDE4Ny4xNzk0OTA4MDE3*_ga_NEXN8H46L5*czE3OTQ5MDgwMTckbzEkZzAkdDE3OTQ5MDgwMTckajYwJGwwJGgxMzYyMzU4MDkw 
-	Something with LED and Art



Communication between Python and Arduino:
-	Two directions
o	Arduino inputs -->  Python / Pygame interface
o	Python commands/data -->   Arduino display, sound, movement
-	Setup (pyserial)
o	Virtual env (python -m venv env --> activate) or PyCharm package manager
o	Install pyserial (pip install pyserial)
-	Port & connection check
o	Find port via python check_ports.py (plug/unplug diff; e.g., COM4, /dev/ttyUSB0, /dev/cu.usbmodem2101; changes per USB port)
o	Upload serial_demo.ino
o	Run arduino_serial.py -->  mode 1 (Continuous Reading)
o	Close Arduino IDE Serial Monitor first (single-connection limit)

Excercises:
-	Ex. 1: Arduino -->  Python (DHT11)
o	Wire DHT11 (+ to 5V, - to GND, out to pin 7); Adafruit DHT library
o	Serial.begin(115200), print temp & humidity
o	Read in arduino_serial.py mode 1; uncomment parsing_demo(data)
-	Ex. 2: Python -->  Arduino (Commands)
o	Run arduino_serial.py mode 2
o	Read line (Serial.available(), readStringUntil('\n'), .trim())
o	On "BLINK" command -->  blink pin 13 LED twice 


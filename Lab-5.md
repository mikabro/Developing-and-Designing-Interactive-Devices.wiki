Lab 5 Questions - Worked with ym434

### Part A

a) The range is 0 to 1023.

b) The ADC has 10 bits according to the documentation, and that is the amount that I am seeing.
 

### Part B

1. IR Distance Sensor

According to the sensor documentation, the sensor works best when objects are 20cm to 150 cm away from the sensor. The voltage increases at a steady rate as the object approaches the sensor, but when the sensor is around 3 inches away from the object, the voltage decreases sharply. This roughly matches with the graph in the documentation, but the voltage seemed to taper off around at around one foot away from the sensor.
### Photos 
<img src="https://github.com/mikabro/Developing-and-Designing-Interactive-Devices/blob/master/images/documentationgraph.png" width=400px alt="Documentation Results, part 1/2">
<img src="https://github.com/mikabro/Developing-and-Designing-Interactive-Devices/blob/master/images/DrawingGraph.jpg" width=400px alt="Our Results, part 2/2">



2. Accelerometer 

normal: 351, 350, 427 
down Y: 352, 275, 368 
up X: 284, 346, 367 
up Y: 354,416,350 
down X: 424, 345, 356

### Code
```
// these constants describe the pins. They won't change:
const int groundpin = 18;             // analog input pin 4 -- ground
const int powerpin = 19;              // analog input pin 5 -- voltage
const int xpin = A1;                  // x-axis of the accelerometer
const int ypin = A2;                  // y-axis
const int zpin = A3;                  // z-axis (only on 3-axis models)

void setup() {
  // initialize the serial communications:
  Serial.begin(9600);

  // Provide ground and power by using the analog inputs as normal digital pins.
  // This makes it possible to directly connect the breakout board to the
  // Arduino. If you use the normal 5V and GND pins on the Arduino,
  // you can remove these lines.
  pinMode(groundpin, OUTPUT);
  pinMode(powerpin, OUTPUT);
  digitalWrite(groundpin, LOW);
  digitalWrite(powerpin, HIGH);
}

void loop() {
  // print the sensor values:
  Serial.print(analogRead(xpin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(ypin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(zpin));
  Serial.println();
  // delay before next reading:
  delay(100);
}
```
### Part C
<img src="https://github.com/mikabro/Developing-and-Designing-Interactive-Devices/blob/master/images/FullSizeRender.jpg" width=600px>

### Part D
1a) <a href="https://docs.google.com/drawings/d/1Vqq6K6a8kj5xkA8btvtd5bxlY65jrDM5SdZIXTL9VEc/edit?usp=sharing">State Diagram</a>

2a) 1024 samples can be stored in internal memory.

2b) The analog values (0 to 1023) can be divided by 4 and mapped to a range of 0 to 255, so the data can be byte sized and able to be stored by the EEPROM.

3) Raspberry Pi was not used.

4) 
### <a href="https://youtu.be/mMGPwjzVaJ8">Video</a>

### Code
```
#include <EEPROM.h>

int addr = 0;
int address = 0;
byte value;
int sensorPin1 = A0;    // select the input pin for the potentiometer
int sensorPin2 = A1;
int sensorPin3 = A2;
int sensorPin4 = A3;
int sensorPin5 = A4;
int sensorValue1 = 0;  // variable to store the value coming from the sensor
int sensorValue2 = 0;
int sensorValue3 = 0;
int sensorValue4 = 0;
int sensorValue5 = 0;
int LED_01 = 13;
int LED_02 = 12;
int LED_03 = 11;
int LED_04 = 10;
int LED_05 = 9;
int keys[] = {0, 0, 0, 0, 0};

void setup() {
  // declare the ledPin as an OUTPUT:
  Serial.begin(9600);
  pinMode(LED_01, OUTPUT);
  pinMode(LED_02, OUTPUT);
  pinMode(LED_03, OUTPUT);
  pinMode(LED_04, OUTPUT);
  pinMode(LED_05, OUTPUT);
  Serial.println("ready to learn piano?");
}

void loop() {
  Serial.println("try press some keys: ");
  
  // read the value from the sensor:
  sensorValue1 = analogRead(sensorPin1);
  sensorValue2 = analogRead(sensorPin2);
  sensorValue3 = analogRead(sensorPin3);
  sensorValue4 = analogRead(sensorPin4);
  sensorValue5 = analogRead(sensorPin5);

  if (sensorValue1 < 300) {
    keys[0] = 1;
  }
  if (sensorValue2 < 300) {
    keys[1] = 1;
  }
  if (sensorValue3 < 300) {
    keys[2] = 1;
  }
  if (sensorValue4 < 300) {
    keys[3] = 1;
  }
  if (sensorValue5 < 300) {
    keys[4] = 1;
  }
  
  led_on();
  led_off();
  write(sensorValue1);
  write(sensorValue2);
  write(sensorValue3);
  write(sensorValue4);
  write(sensorValue5);

  for (int i = 0; i < 5; i++) {
    read(i);
  }

  clear_keys();
  
  delay(1000);
}

void debug() {
  Serial.print("s1: ");
  Serial.println(sensorValue1);
  Serial.print("s2: ");
  Serial.println(sensorValue2);
  Serial.print("s3: ");
  Serial.println(sensorValue3);
  Serial.print("s4: ");
  Serial.println(sensorValue4);
  Serial.print("s5: ");
  Serial.println(sensorValue5);
}

void clear_keys() {
  for (int i = 0; i < 5; i++) {
    keys[i] = 0;
  }
}

void led_on() {
  int i = 0;
  for (int pin = 13; pin > 8; pin--) {
    if (keys[i] == 1) {
      digitalWrite(pin, HIGH);
    }
    i++;
  }
  delay(1000);
}

void led_off() {
  int i = 0;
  for (int pin = 13; pin > 8; pin--) {
    if (keys[i] == 1) {
      digitalWrite(pin, LOW);
    }
    i++;
  }
  delay(1000);
}

void write(int sensorValue) {
  int val = sensorValue / 4;
  EEPROM.write(addr, val);
  addr = addr + 1;
  if (addr == EEPROM.length()) {
    addr = 0;
  }
}

void read(int key) {
  value = EEPROM.read(address);

  if (value < 100) {
    Serial.print(address);
    Serial.print("\t");
    switch (key) {
      case 0:
        Serial.print("THUMB NOTE C");
        break;
      case 1:
        Serial.print("INDEX NOTE D");
        break;
      case 2:
        Serial.print("MIDDLE NOTE E");
        break;
      case 3:
        Serial.print("RING NOTE F");
        break;
      case 4:
        Serial.print("PINKY NOTE G");
        break;
      default:
        Serial.print("NONE");
    }
    Serial.print("\t");
    Serial.print(value, DEC);
    Serial.println();
  }

  address = address + 1;
  if (address == EEPROM.length()) {
    address = 0;
  }
}
```


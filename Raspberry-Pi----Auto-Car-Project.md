# Auto Car Project

## Hardware
* Raspberry Pi
* L298N Dual H Bridge DC Motor Drive
* Ultrasonic Module HC-SR04 Distance Sensor
* 4 yellow motors

## Software
* C++ language
  * [link](Onepiece/blob/master/blynk/autocar/main.cpp)
* Blynk
  * version:0.4.10
  * working dir:blynk0.4.10/libraries/Blynk/linux/main.cpp

## Code
  * Setup distance sensor related GPIO
    * Use GPIO 2 as OUTPUT
    * Use GPIO 3 as INPUT
  * Setup L298N Dual H Bridge DC Motor Drive related GPIO
    * Use GPIO 17, 18, 23 and 24 as OUTPUT
  * Add call back function for
    * timer event
    * distance sensor
```
void setup()
{
  printf("Setup - uptime: %i\n", uptime);
  printf("Setup - milis time: %i\n", millis());

  // echoPin and trigPoin for the distance sensor
  unsigned int echoPin = 3;
  unsigned int trigPin = 2;
  
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(17, OUTPUT);
  pinMode(18, OUTPUT);
  pinMode(23, OUTPUT);
  pinMode(24, OUTPUT);
 
  // Call back function for timer event and distance sensor
  timer.setInterval(1000L, myTimerEvent);
  timer.setInterval(1000L, distanceSensor);
}
```
  * Timer event
     * Print the running time each 1 second to V10
```
void myTimerEvent()
{
    if (millis() % 10000 == 0)
    {
        printf("My Timer Event 2 - %i (ms)\n", millis());
    }

    Blynk.virtualWrite(V10, millis()/1000);
}
```
  * Distance Sensor
    * Turn on the singnal on 2ms and turn off the signal on 10m
    * Use to calculate the singla return time and calculate the object distance
```
int getDistance()
{
  unsigned int echoPin = 3;
  unsigned int trigPin = 2;

  digitalWrite (trigPin, LOW);

  delayMicroseconds(2);
  digitalWrite (trigPin, HIGH);

  delayMicroseconds(10);
  digitalWrite (trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH, 1000000);
  int distance = (duration/2) / 29.1;

  return distance;

}
```

## GPIO Connection
Raspberry Pi GPIO Setup to L298N Dual H Bridge DC Motor Drive setup
  * PIN 2 (5V PWR) connect to Motor Power supply
  * PIN 39 (GND) connect to GND
  * PIN 11 (GPIO 17) connect to IN4
  * PIN 12 (GPIO 18) connect to IN3 
  * PIN 16 (GPIO 23) connect to IN2
  * PIN 18 (GPIO 24) connect to IN1

L298N Dual H Bridge DC Motor Drive setup
  * OUT1 connect to motor GND
  * OUT2 connect to motor PWD
  * OUT3 connect to motor GND
  * OUT4 connect to motor PWD

Raspberry Pi GPIO Setup to Ultrasonic Module HC-SR04 Distance Sensor
  * PIN 3 (GPIO 2) connect to Trig
  * PIN 4 (5V PWR) connect to VCC (PWD)
  * PIN 5 (GPIO 3) connect to Echo
  * PIN 6 (GND) connect to GND
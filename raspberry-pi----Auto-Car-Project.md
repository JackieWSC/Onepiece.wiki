# Auto Car Project

## Hardware
* Raspberry Pi
* L298N Dual H Bridge DC Motor Drive
* Ultrasonic Module HC-SR04 Distance Sensor
* 4 yellow motors

## Software
* C++ language
* Blynk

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
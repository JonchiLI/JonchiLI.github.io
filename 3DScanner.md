# Innovator Journal: Arduino 3D Scanner

## 1. Project Overview

For this unit, I have been working on building a 3D scanner using an Arduino Uno R3, A4988 stepper motor drivers, and stepper motors.

My goal is to create a camera-free scanner that can measure the surface of an object and eventually reconstruct it as a 3D model.

The current design uses stepper motors to control the movement of the scanning platform. I plan to use a Sharp GP2Y0A21YK0F infrared distance sensor to collect measurements from the object. By combining the distance measurements with the positions of the motors, I hope to generate a 3D point cloud using Python.

## 2. Progress So Far

### Day 1: First Attempt at Controlling a Stepper Motor

On the first day, I started by connecting my stepper motor to the A4988 driver and Arduino. However, I made a mistake when connecting the capacitor used with the external motor power supply. I accidentally reversed its positive and negative terminals, which caused it to pop.

This taught me that even relatively simple electronic circuits require careful attention to component polarity. I also realized that I needed to understand the purpose of each component instead of just following wiring diagrams.

**Image: Initial circuit setup**

![Initial circuit setup](images/initial-circuit.jpg)

### Day 2: Research and First Successful Motor Test

For the next class, I came prepared with more research about the A4988 driver and its connections. I also looked into the capacitor requirements and learned more about how the external motor power supply works.

After reviewing the documentation and correcting my wiring, I successfully got one stepper motor working with the Arduino.

This was my first major milestone. I learned how the A4988 uses STEP and DIR signals from the Arduino to control the motor's movement and direction.

I also learned an important distinction about the capacitor: although my motor was able to run during testing without the external capacitor, the A4988 documentation recommends using one across VMOT and GND to protect the driver from voltage spikes.

**Image: Successful single-motor test**

![Stepper motor working](images/single-motor-test.jpg)

**Video: First successful motor movement**

[Watch my first motor test](videos/single-motor-test.mp4)

### Outside of Class: Controlling Two Stepper Motors

Outside of class, I continued experimenting with the Arduino and managed to control two stepper motors using a single Arduino board.

I used separate Arduino output pins to control the motors independently. This allowed me to experiment with controlling multiple motors without needing a second Arduino.

This was an important step for my 3D scanner because I realized that I could use multiple motors for different movements.

For example:
- One motor could rotate the scanning platform.
- A second motor could move the sensor vertically.

This would allow the scanner to collect measurements from different positions instead of only scanning one horizontal section.

**Image: Two-motor setup**

![Two stepper motors connected to Arduino](images/two-motor-setup.jpg)

**Video: Controlling two motors**

[Watch my two-motor test](videos/two-motor-test.mp4)

## 3. Arduino Programming

### Initial Code: Single Output Test

I initially started with the Arduino Blink example. I used digital pin 3 as an output and repeatedly switched it between HIGH and LOW.

```cpp
void setup() {
  pinMode(3, OUTPUT);
}

void loop() {
  digitalWrite(3, HIGH);
  delay(1000);

  digitalWrite(3, LOW);
  delay(1000);
}
```

This helped me understand how Arduino digital outputs work. When connected to the STEP input of an A4988, each rising pulse requests one motor step. However, the Blink example alone does not control motor direction.

### Updated Code: Two Stepper Motors

I later expanded the program to control two separate A4988 drivers using one Arduino Uno R3.

I assigned separate STEP and DIR pins to each motor. This allows me to control their movement and direction independently.

```cpp
/*
  Two Stepper Motor Control
  Arduino Uno R3 + 2 A4988 Drivers

  Motor 1: STEP = 3, DIR = 2
  Motor 2: STEP = 5, DIR = 4
  ENABLE = 8 (shared)
*/

const int STEP1 = 3;
const int DIR1 = 2;

const int STEP2 = 5;
const int DIR2 = 4;

const int ENABLE = 8;

const int stepDelay = 1000;

void setup() {
  pinMode(STEP1, OUTPUT);
  pinMode(DIR1, OUTPUT);

  pinMode(STEP2, OUTPUT);
  pinMode(DIR2, OUTPUT);

  pinMode(ENABLE, OUTPUT);

  digitalWrite(ENABLE, LOW);
}

void moveMotor1(int steps, bool direction) {
  digitalWrite(DIR1, direction);

  for (int i = 0; i < steps; i++) {
    digitalWrite(STEP1, HIGH);
    delayMicroseconds(stepDelay);
    digitalWrite(STEP1, LOW);
    delayMicroseconds(stepDelay);
  }
}

void moveMotor2(int steps, bool direction) {
  digitalWrite(DIR2, direction);

  for (int i = 0; i < steps; i++) {
    digitalWrite(STEP2, HIGH);
    delayMicroseconds(stepDelay);
    digitalWrite(STEP2, LOW);
    delayMicroseconds(stepDelay);
  }
}

void loop() {
  moveMotor1(200, HIGH);
  moveMotor2(200, HIGH);

  delay(1000);

  moveMotor1(200, LOW);
  moveMotor2(200, LOW);

  delay(1000);
}
```

The program currently moves the two motors sequentially. My next programming goal is to coordinate their movements more precisely for the actual scanning process.

**Code reference:** [Arduino Digital Output Documentation](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/)

## 4. Current Design and Overall Plan

My current plan is to build a camera-free 3D scanner using an IR distance sensor.

The scanner will have three main systems:

### A. Motor Control

The Arduino Uno R3 will control the stepper motors through A4988 drivers.

- Motor 1: Rotates the object on a platform.
- Motor 2: Moves the sensor vertically.
- Arduino: Controls both motors through separate output pins.

### B. Distance Measurement

I plan to use a Sharp GP2Y0A21YK0F infrared distance sensor.

The sensor measures the distance between itself and the object's surface. The Arduino will collect these measurements at different motor positions.

### C. 3D Reconstruction

After collecting the measurements, I plan to transfer the data to my computer using serial communication.

I will use Python to:
- Process the collected distance measurements.
- Convert the measurements and motor positions into 3D coordinates.
- Generate a 3D point cloud.
- Visualize the scanned object using Open3D.

## 5. Current Status

| Component / Task | Status |
|---|---|
| Arduino Uno R3 setup | Completed |
| A4988 driver testing | Completed |
| Single stepper motor control | Completed |
| Two stepper motor control | Completed |
| Rotating platform | In progress |
| IR distance sensor integration | Not started |
| Vertical scanning mechanism | Not started |
| Python data collection | Not started |
| 3D point cloud reconstruction | Not started |

## 6. Challenges and Lessons Learned

One of my biggest challenges so far was incorrectly connecting the capacitor on the first day. This resulted in a failed component and taught me to pay much closer attention to polarity and circuit diagrams.

Another challenge was understanding how the A4988 driver communicates with the Arduino. Initially, I was not completely familiar with the STEP and DIR pins, but after researching and experimenting, I was able to control the motor successfully.

One important insight I gained is that controlling multiple motors with one Arduino is possible by assigning different control pins to different motor drivers. This gives me more flexibility when designing the actual scanner.

I also learned that testing individual components before combining them makes troubleshooting much easier.

Overall, I learned that building a project like this requires a combination of research, experimentation, troubleshooting, and gradual improvements.

## 7. Next Steps

My next goals are:

1. Finalize the wiring and current settings for both stepper motors.
2. Connect and test the IR distance sensor.
3. Build a stable rotating platform for objects.
4. Develop a vertical movement mechanism for the sensor.
5. Write Arduino code to coordinate motor movement and distance measurements.
6. Transfer the collected data to Python.
7. Use Open3D to generate and visualize a 3D point cloud.

My ultimate goal is to have a working scanner that can take an ordinary physical object, collect measurements from its surface, and reconstruct its shape as a digital 3D model.

## 8. Resources and References

- [Pololu A4988 Stepper Motor Driver Documentation](https://www.pololu.com/product/1182) – Used to understand the driver's wiring, power requirements, current limiting, and capacitor recommendations.
- [A4988 Driver Datasheet](https://www.pololu.com/file/download/a4988_Datasheet.pdf?file_id=0J450) – Reference for understanding the driver's internal operation and control signals.
- [Arduino Digital Output Documentation](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/) – Used to understand Arduino output signals.
- [Arduino Stepper Library Documentation](https://docs.arduino.cc/libraries/stepper/) – Reference for stepper motor programming.
- [Open3D Documentation](https://www.open3d.org/docs/) – Planned resource for visualizing and processing 3D point clouds.
- [OpenCV Documentation](https://docs.opencv.org/) – Additional reference for future data processing.

---

## Overall Reflection

So far, I have made good progress on the motor-control side of the project. I went from an unsuccessful first attempt to successfully controlling one motor, and eventually two motors using one Arduino board.

Although the actual 3D scanning system is not complete yet, I now have a working foundation for its mechanical movement. My next challenge is integrating the distance sensor and figuring out how to turn the measurements into an actual 3D model.

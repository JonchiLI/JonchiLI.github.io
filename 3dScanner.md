# Innovator Journal: Arduino 3D Scanner

## 1. Project Overview

Over four weeks, I worked on building a camera-free 3D scanner using an Arduino Uno R3, two stepper motors, A4988 motor drivers, a CNC Shield V3, and a Sharp GP2Y0A21YK0F infrared distance sensor.

My goal was to build a system that could measure an object's surface from different positions and use those measurements to create a 3D representation. Instead of using a camera, the scanner uses a distance sensor. The stepper motors control the relative positions of the object and sensor, while the Arduino collects sensor readings and sends them to a computer.

The project had three main technical parts:

1. **Hardware and mechanical assembly:** Connecting the motors and drivers, organizing the electronics, and building a mount for the sensor.
2. **Arduino programming:** Controlling the motors in a planned sequence, reading the distance sensor, and sending measurements through serial communication.
3. **Computer software:** Receiving the Arduino data with Python and using it to process and visualize measurements.

The process was not as smooth as I initially expected. I made mistakes with the electronics, had to change the wiring setup, and spent time adjusting the motor movement because the actual hardware did not always behave the way the code predicted. I also used AI tools to help develop the software, but I still had to test the code with the real hardware and explain what was not working.

## 2. Four-Week Process

### Week 1: First Attempt at Controlling a Stepper Motor

On the first day, I started by connecting a stepper motor to an A4988 driver and the Arduino. However, I made a mistake when connecting the capacitor used with the external motor power supply. I accidentally reversed its positive and negative terminals, which caused it to pop.

This was an obvious setback, but it taught me that I needed to understand the purpose and polarity of each component instead of just following a wiring diagram. Before powering a circuit, I needed to check the connections more carefully.

**Image: Initial circuit setup**

![Initial Arduino and A4988 driver wiring](images/single-driver-wiring.jpg)

For the next class, I came prepared with more research about the A4988 driver and its connections. I also looked into the capacitor requirements and learned more about how the external motor power supply works.

After reviewing the documentation and correcting my wiring, I successfully got one stepper motor working with the Arduino. This was my first major milestone. I learned how the A4988 uses two main signals:

- **STEP:** Each pulse tells the driver to move the motor by one step.
- **DIR:** Sets the direction of the motor's movement.

I also learned that the capacitor across VMOT and GND helps protect the driver from voltage spikes. Although the motor ran during an early test without the capacitor, that does not mean the capacitor is unnecessary.

**Image: Successful single-motor test**

![A4988 driver connected to the Arduino during the initial motor test](images/single-driver-wiring.jpg)

**Video: First successful motor movement**

[Watch the stepper motor test](videos/stepper-motor-test.mov)

### Week 2: Controlling Two Stepper Motors

After getting one motor to work, I continued experimenting outside of class and managed to control two stepper motors using one Arduino board.

I used separate Arduino output pins for the two drivers so I could control the motors independently. This mattered because the scanner needed two different movements: one motor would rotate the object, while the other would move the sensor.

At this stage, I could make both motors move, but I had not yet developed the complete scanning sequence. The first program moved the motors sequentially. That was enough to test the basic controls, but it was not yet enough to collect measurements in a coordinated way.

**Image: Two-motor setup**

![CNC Shield V3, stepper drivers, wiring, and scanner mechanism](images/cnc-shield-and-scanner-setup.jpg)

**Video: Controlling two motors**

[Watch the scanner mechanical assembly test](videos/scanner-mechanical-assembly.mov)

### Week 3: Reorganizing the Electronics with CNC Shield V3

As the project became more complicated, the original loose jumper-wire setup became harder to manage. I switched to a CNC Shield V3 mounted on the Arduino. The shield provided dedicated X- and Y-axis driver slots and motor connections, which made the wiring more organized.

My setup became:

- **X-axis / bottom motor:** Rotates the object or platform.
- **Y-axis / top motor:** Moves the sensor through its scanning range.
- **A4988 drivers:** Control the stepper motors.
- **Arduino Uno R3 and CNC Shield:** Send the STEP and DIR signals to the drivers.
- **IR sensor:** Connects to an analog input so the Arduino can read its output.

One thing that initially confused me was how the CNC Shield connected to the Arduino's digital pins. I thought I needed to run separate wires from the shield's STEP and DIR connections to the Arduino pins. I eventually understood that the shield already routes those signals internally. For the common CNC Shield V3 pinout used in my code, X STEP and DIR use D2 and D5, while Y STEP and DIR use D3 and D6.

I also had to pay attention to the microstepping jumpers under the A4988 drivers. These settings change how many pulses are needed for a given motor rotation, so the value in the code needs to match the actual jumper configuration.

**Image: CNC Shield V3 wiring and driver setup**

![CNC Shield V3 and the scanner's motor wiring](images/cnc-shield-and-scanner-setup.jpg)

**Image: Close-up of stepper drivers and jumpers**

![CNC Shield V3 with the stepper driver modules installed](images/cnc-shield-and-scanner-setup.jpg)

### Week 4: Mechanical Assembly, Sensor Integration, and Software

I assembled the physical scanner using a 3D-printed bracket or mount that connected the two stepper motors and held the IR distance sensor.

The sensor I used was the Sharp GP2Y0A21YK0F. It produces an analog output related to the distance between the sensor and an object. The Arduino reads this output using `analogRead()`.

The most challenging part was coordinating the mechanical movement with the sensor readings. My intended sequence was:

1. The X motor moves the object by 10 degrees.
2. X stops so the mechanism can settle.
3. The Y motor sweeps through its scanning angle while the Arduino collects sensor readings.
4. Y returns to its starting position.
5. X moves to the next position and the process repeats.

I had to revise the motor timing and angles several times. In particular, the Y motor sometimes vibrated or moved in a way that did not match the angle I expected. I experimented with slower movement, acceleration and deceleration, and a smaller scanning angle. The original 180-degree Y movement was too large for the physical arrangement, so I reduced it to 100 degrees in the version documented below.

This showed me that the angle requested in software is not automatically the exact physical angle achieved by the mechanism. The result can depend on the motor's step configuration, microstepping settings, mechanical resistance, and whether the motor misses steps. Also, the code's assumed starting position is not the same as a true physical home position. A limit switch or other position feedback would be needed for more reliable homing.

**Image: Assembled 3D scanner with 3D-printed bracket**

![The scanner's CNC Shield, motor wiring, and mechanical assembly](images/cnc-shield-and-scanner-setup.jpg)

**Image: Live 3D plot output from Python**



**Video: Full scanning sequence in action**

[Watch the IR sensor mount test](videos/ir-sensor-mount-test.mov)

## 3. Arduino Programming

I built up the Arduino program in stages. Keeping the early versions is useful because they show how I went from testing one digital output to controlling two motors and then coordinating the scanner.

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

I assigned separate STEP and DIR pins to each motor. This allowed me to control their movement and direction independently. The two motors moved sequentially in this test, which made it easier to check each motor before writing the more complicated scanning sequence.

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

The next step was to coordinate the motors more precisely. Instead of simply rotating each motor for a fixed number of steps, I needed X to move a small amount, pause, and let Y complete a scan before X moved again.

**Code reference:** [Arduino Digital Output Documentation](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/)

### Final Code: Coordinated 3D Scan Sequence

For the scanning program, I changed the pin assignments to match the CNC Shield V3. In this version, X moves in 10-degree increments up to 170 degrees and then returns. At each X position, Y sweeps through 100 degrees and returns. During the Y movement, the Arduino reads the IR sensor every 10 steps and sends the step position, raw analog value, and calculated voltage to the computer through serial communication.

```cpp
/*
  3D Scanner - CNC Shield V3

  X = Bottom motor (object rotation)
  Y = Top motor (sensor movement)
*/

const int X_STEP = 2;
const int X_DIR  = 5;

const int Y_STEP = 3;
const int Y_DIR  = 6;

const int ENABLE = 8;
const int IR_SENSOR = A0;

// Motor configuration
const int MOTOR_STEPS = 200;

// Must match the A4988 jumper settings
const int MICROSTEPS = 1;

// Scanning angles
const float X_INCREMENT = 10.0;
const float X_MAX_ANGLE = 170.0;
const float Y_SCAN_ANGLE = 100.0;

// X speed: larger delay = slower
const int X_DELAY = 8000;

// Y acceleration settings
const int Y_START_DELAY = 10000;
const int Y_RUN_DELAY = 7000;
const int Y_ACCEL_STEPS = 40;

// Sensor settings
const int SENSOR_INTERVAL = 10;

// Convert degrees to step pulses
int angleToSteps(float angle) {
  return round(
    angle * MOTOR_STEPS * MICROSTEPS / 360.0
  );
}

// Move X at a constant speed
void moveX(int steps, bool direction) {
  digitalWrite(X_DIR, direction);

  for (int i = 0; i < steps; i++) {
    digitalWrite(X_STEP, HIGH);
    delayMicroseconds(5);
    digitalWrite(X_STEP, LOW);
    delayMicroseconds(X_DELAY);
  }
}

// Move Y with acceleration and deceleration
void moveY(int steps, bool direction) {
  digitalWrite(Y_DIR, direction);

  for (int i = 0; i < steps; i++) {

    // Calculate acceleration/deceleration
    int rampPosition = min(i, steps - 1 - i);
    int ramp = min(rampPosition, Y_ACCEL_STEPS);

    // Gradually reduce delay to increase speed
    long currentDelay =
      Y_START_DELAY -
      ((long)(Y_START_DELAY - Y_RUN_DELAY) *
      ramp / Y_ACCEL_STEPS);

    digitalWrite(Y_STEP, HIGH);
    delayMicroseconds(5);

    digitalWrite(Y_STEP, LOW);
    delayMicroseconds(currentDelay);

    // Collect sensor readings
    if (i % SENSOR_INTERVAL == 0) {
      readSensor(i);
    }
  }
}

// Read IR sensor
void readSensor(int position) {
  int raw = analogRead(IR_SENSOR);
  float voltage = raw * (5.0 / 1023.0);

  Serial.print("Y step: ");
  Serial.print(position);

  Serial.print(" | IR raw: ");
  Serial.print(raw);

  Serial.print(" | Voltage: ");
  Serial.println(voltage, 3);
}

// Complete one Y scan
void scanY() {
  int ySteps = angleToSteps(Y_SCAN_ANGLE);

  Serial.println("Y scanning forward...");
  moveY(ySteps, HIGH);

  delay(1000);

  Serial.println("Y returning...");
  moveY(ySteps, LOW);

  delay(1000);
}

// One X movement followed by one Y scan
void scanPosition(bool direction) {
  int xSteps = angleToSteps(X_INCREMENT);

  Serial.println("Moving X...");
  moveX(xSteps, direction);

  // Allow the mechanism to settle
  delay(1500);

  Serial.println("Starting Y scan...");
  scanY();

  // Extra settling time before next X movement
  delay(1500);
}

void setup() {
  pinMode(X_STEP, OUTPUT);
  pinMode(X_DIR, OUTPUT);

  pinMode(Y_STEP, OUTPUT);
  pinMode(Y_DIR, OUTPUT);

  pinMode(ENABLE, OUTPUT);

  digitalWrite(ENABLE, LOW);

  Serial.begin(9600);

  Serial.println("3D Scanner Initialized");
  Serial.println("Current physical position assumed as zero.");
}

void loop() {

  // X moves from 0 to 170 degrees
  for (int i = 0; i < 17; i++) {
    scanPosition(HIGH);
  }

  // X returns from 170 to 0 degrees
  for (int i = 0; i < 17; i++) {
    scanPosition(LOW);
  }

  Serial.println("Full scan completed.");

  delay(3000);
}
```

A few details in this code were important to understand:

- `angleToSteps()` converts a requested angle into step pulses. It assumes a 200-step motor and uses the `MICROSTEPS` value, which needs to match the driver jumpers.
- `moveX()` controls the platform motor at a constant pulse interval.
- `moveY()` changes the pulse interval near the beginning and end of the movement to create a basic acceleration and deceleration ramp.
- `readSensor()` reads the analog output and prints the raw reading and an approximate voltage.
- `scanPosition()` makes sure the X movement finishes before the Y scan begins.

The voltage formula uses the Arduino Uno's 10-bit ADC range of 0–1023 and assumes a 5 V reference. The voltage is not itself a distance in centimeters. The IR sensor would need a calibration or conversion method to turn its output into an accurate distance.

## 4. Python Software and 3D Visualization

The Arduino handled the motors and sensor readings, but I also needed a computer program to receive and visualize the measurements.

I used Python for this part. The software work involved:

- `pyserial` to read data sent by the Arduino over serial communication.
- `numpy` to organize and process numerical measurements.
- `matplotlib` to plot and visualize data.
- `Open3D` as a library for working with 3D point clouds.

The general idea was to combine the distance reading with the motor positions. The X position represents the object's rotational position, while the Y position represents the sensor's scanning position. The distance reading provides information about how far the surface is from the sensor. These values can then be converted into coordinates and displayed as a point cloud.

**Image: Live 3D plot output from Python**



**Video: Scanner and computer testing**

[Watch the scanner computer test](videos/scanner-computer-test.mov)

The graph was an important step because it let me see the measurements in a more visual form instead of only reading numbers in the serial monitor. However, a visualization is not automatically a perfectly accurate 3D reconstruction. The accuracy still depends on reliable motor positions, sensor calibration, and the coordinate calculations.

## 5. Resources and AI Use

AI was an important part of my software-development process. I used **Gemini** to help create and revise the Arduino and Python software. I also used **ChatGPT** during troubleshooting and development, especially when I needed explanations of the CNC Shield pin layout, motor-control behavior, and code changes.

I used Gemini because writing a complete program for two stepper motors, an analog distance sensor, serial communication, and Python visualization was beyond what I could comfortably write from scratch at the beginning. Rather than trying to solve the entire software problem at once, I described the hardware and the behavior I wanted, then tested and revised the generated code.

My process looked like this:

1. **Explaining the hardware:** I described the Arduino Uno, A4988 drivers, CNC Shield V3, two motors, and IR sensor so the software could use the correct pin assignments and components.
2. **Creating the first motor-control code:** I used AI to help build functions that send STEP and DIR signals to the motors.
3. **Explaining the scanning sequence:** I described how X should move in 10-degree increments and wait for Y to finish its scan before moving again. AI helped turn that description into functions, loops, and timing logic.
4. **Adding sensor readings:** I asked for help reading the analog sensor output and sending the raw readings and voltage through the Arduino serial connection.
5. **Developing the Python side:** I used Gemini to help create the computer-side software for receiving serial data and visualizing the measurements with Python libraries.
6. **Debugging through testing:** When the motors did not move as expected, I described the behavior and asked for possible code changes. For example, when Y vibrated or moved too far, I worked through changes to its timing and scanning angle.

ChatGPT was also useful when I needed to understand how the CNC Shield routed its pins internally. I initially thought I needed extra wires between the shield's STEP/DIR connections and the Arduino's digital pins. Getting an explanation of the shield's internal connections helped me understand why those extra wires were not needed.

AI did not make the physical problems disappear. Generated code could look reasonable but still behave differently when uploaded to the actual scanner. I had to test the motors, observe their movement, explain the difference between the expected and actual result, and revise the program. I also needed to understand enough of the code to identify which settings controlled angles, speed, and sensor-reading intervals.

This project taught me to use AI as a programming assistant rather than treating its output as automatically correct. It helped me move faster through unfamiliar code, but I still had to connect the software to the real hardware and judge whether the result made sense.

### Other Resources

- [Pololu A4988 Stepper Motor Driver Documentation](https://www.pololu.com/product/1182) – Used to understand the driver's wiring, power requirements, current limiting, and capacitor recommendations.
- [A4988 Driver Datasheet](https://www.pololu.com/file/download/a4988_Datasheet.pdf?file_id=0J450) – Reference for understanding the driver's operation and control signals.
- [Arduino Digital Output Documentation](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/) – Used to understand Arduino output signals.
- [Arduino Stepper Library Documentation](https://docs.arduino.cc/libraries/stepper/) – Reference for stepper motor programming.
- [Open3D Documentation](https://www.open3d.org/docs/) – Reference for working with and visualizing 3D point clouds.
- [NumPy Documentation](https://numpy.org/doc/) – Reference for numerical processing.
- [Matplotlib Documentation](https://matplotlib.org/stable/) – Reference for plotting data.
- [PySerial Documentation](https://pyserial.readthedocs.io/) – Reference for serial communication between Python and Arduino.
- [OpenCV Documentation](https://docs.opencv.org/) – Additional reference for possible future image and data-processing work.

## 6. Groupwork Discussion

Although this was a group project, I also spent time independently testing the motors and developing the software outside of class.

**My contributions:** I took the lead on [add the parts you personally handled, such as motor wiring, Arduino programming, CNC Shield setup, software development, or testing]. I also worked on [add another specific contribution].

**My group members:** [Add each group member's name and describe what they contributed. Be specific about their work on the mechanical design, wiring, research, assembly, testing, or other parts of the project.]

One thing I learned from working in a group was that the different parts of the scanner depended on each other. A wiring problem could prevent the code from working, while a mechanical problem could make a motor's programmed movement inaccurate. We needed to communicate about what each person had tested and what still needed attention.

[Add one specific example of how a group member helped you or how you helped someone else in your group.]

## 7. Classroom Community

Beyond my own group, I [add a real example of how you asked another student or teacher for help]. I also [add a real example of how you offered help, shared a resource, explained something, or supported another group].

I learned that building classroom community does not always mean directly working on another person's project. Sharing a useful explanation, asking a question that helps someone think through a problem, or comparing troubleshooting ideas can also help the class make progress.

## 8. Challenges and Lessons Learned

Looking back, this project involved more troubleshooting than I expected.

My first major mistake was reversing the capacitor polarity. It taught me to understand the components before connecting them and to check the circuit carefully before powering it.

Another challenge was understanding how the A4988 driver communicated with the Arduino. I started with a very basic digital-output test, then gradually developed code to control two motors. When I switched to the CNC Shield, I had to learn how its internal pin connections worked instead of assuming I needed to wire every signal manually.

The motor movement was also difficult to get right. The Y motor sometimes vibrated instead of moving smoothly, and the physical angle did not always match the programmed angle. I learned that software instructions alone cannot guarantee accurate physical movement. The driver configuration, microstepping, motor speed, mechanical resistance, and position reference all matter.

Finally, connecting the Arduino program to Python made me think about the scanner as one complete system. Collecting sensor readings was only one part of the task. I also needed to send the data to the computer, organize it, and turn it into something visual.

The biggest lesson I learned was that engineering involves testing assumptions. I often had an idea of what should happen, but the actual result was different. Instead of assuming the code was correct or that the hardware was broken, I had to look at the behavior, identify what might be causing it, and test changes.

## 9. Final Status and Future Improvements

By the end of the four weeks, I had built the main hardware setup, tested control of both motors, integrated the IR sensor into the Arduino code, and developed software for serial data and visualization.

| Component / Task | Status |
|---|---|
| Arduino Uno R3 setup | Completed |
| A4988 driver testing | Completed |
| Single stepper motor control | Completed |
| Two stepper motor control | Completed |
| CNC Shield integration | Completed |
| Mechanical assembly | Completed |
| Coordinated X/Y movement | Working, with adjustments needed |
| IR distance sensor integration | Tested |
| Serial communication | Implemented |
| Python visualization | Developed and tested |
| Accurate 3D reconstruction | Needs further improvement |

If I continued the project, I would focus on:

1. Making the Y-axis movement smoother and more consistent.
2. Improving the mechanical stability of the scanner.
3. Calibrating the IR sensor so that its readings correspond to actual distances.
4. Improving the accuracy of the motor positions, potentially with limit switches or other position feedback.
5. Refining the Python processing so the measurements produce a more accurate 3D point cloud.

## 10. Overall Reflection

At the beginning, I mostly thought about the final result: a machine that could scan an object and produce a 3D model. I underestimated how many smaller problems had to be solved before the different parts could work together.

Over four weeks, I learned how to control stepper motors, use motor drivers, organize electronics with a CNC Shield, read analog sensor data, and connect Arduino hardware with Python software. I also learned how to use AI tools as part of software development without assuming that generated code would work perfectly.

The most valuable part was not just getting the motors to move. It was learning how to figure out why something did not work, how to ask for help, and how to make changes based on what I observed. Even though the scanner still has room for improvement, I finished with a much better understanding of how hardware, software, and mechanical design depend on one another.


## Project Media Files

The photographs and video clips used in this journal are stored in the repository alongside this Markdown file:

- `images/single-driver-wiring.jpg` – initial driver and Arduino wiring.
- `images/cnc-shield-and-scanner-setup.jpg` – CNC Shield, wiring, and scanner assembly.
- `videos/stepper-motor-test.mov` – stepper motor test.
- `videos/ir-sensor-mount-test.mov` – IR sensor mount test.
- `videos/scanner-mechanical-assembly.mov` – mechanical assembly test.
- `videos/scanner-computer-test.mov` – scanner and computer test.

The links above are relative paths, so they will work on GitHub as long as the `images/` and `videos/` folders are uploaded next to this journal Markdown file.

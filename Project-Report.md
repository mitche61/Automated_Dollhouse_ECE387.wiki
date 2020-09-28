**Miami University**

**College of Engineering and Computing**
**Department of Electrical and Computer Engineering**

ECE 387 Embedded Systems Designs

Michaela Mitchell

April 24th, 2020

## 1.0 Abstract
In this project I designed a three-story dollhouse to be a high-tech children’s toy and a demonstration of home automation. I implemented an alarm system which is triggered if there is an object within 10 centimeters of the right side of the dollhouse, an elevator system that moves between floors based on a user input via an infrared remote, and an automated LED lighting system on each floor. The status of the dollhouse is shown on a liquid crystal display. In addition to these more standard home automation aspects of the project, the dollhouse can also enter and exit a “Haunted House” mode based on a user input, which causes the elevator to pseudo-randomly move up and down and the LED lights on each floor to pseudo-randomly flicker on and off. The complete system is controlled using a finite state machine implemented on an Arduino microcontroller.

## 2.0 Overview and Discussion of Mechanical Components
The dollhouse used in this project was originally built by my grandfather in the 1970’s using plywood and I refurbished it by repainting it and reimbursing the elevator posts. I drilled holes in the back panels on each floor to place the LEDs in, and cut a small cardboard box to contain the electrical and mechanical components of the designed system on the “roof” of the dollhouse. The final constructed dollhouse is shown below in image 1. This project utilizes electrical hardware components from the Smarza S26 Super Starter Arduino Kit, a simple mechanical pulley system for the elevator, and the program is written in Arduino C. For the elevator pulley system, I mounted the stepper motor on L-brackets and glued a spool of diameter 8.5cm centimeters onto the center shaft. I then secured one end of a string onto the elevator and the other end of the string onto this spool. A photo of the electrical components and the elevator pulley, which were placed on the “roof” of the dollhouse.

## 3.0 Discussion of Circuit and Hardware Components
### 3.1 Overview
For this project, I used an Arduino microcontroller to control the system. The sensors used are an ultrasonic sensor (for the alarm system) and an infrared (IR) receiver module with an infrared remote (the primary interface between the user and the dollhouse). The actuators used are three sets of LEDs (one set for each floor), a stepper motor (for the elevator), a piezo speaker (part of the alarm system), and an liquid crystal display (which shows the state of the dollhouse and communicates the signal received by the IR module). A complete schematic of the circuit is shown in figure 1. It has been landscaped-oriented for easier reading.

### 3.2 Ultrasonic Sensor
I placed the ultrasonic sensor on the roof of the dollhouse facing towards the right. It allows the user to be notified if anyone or anything is within 10 centimeters of the right side of the dollhouse. The ultrasonic ranging module provides 2cm - 400cm non-contact measurement function and the ranging accuracy can reach to 3mm (Sparkfun). The module includes an ultrasonic transmitter, receiver, and integrated control circuit (Sparkfun). If the IO trigger pin is high for at least 10us the module sends eight 40 kHz electromagnetic waves and detects whether there is a reflected signal. If there is a reflected signal, as measured by the IO echo pin, the distance from the sensor is calculated based on the time of high output IO duration from transmitting to receiving the ultrasonic signal using equation 1 below. The timing diagram for the ultrasonic sensor module is shown below in figure 1.

Equation 1: Distance from sensor = (high level time×velocity of sound (340M/S))/2

The ultrasonic sensor trigger and echo pins are connected to Arduino IO pins and the sensor receives power from the Arduino 5V pin and is connected to common ground.

### 3.3 Infrared Sensor
The user of the dollhouse selects their desired floor/state of the dollhouse using the IR remote. I secured the IR detector flush against the cardboard box containing the electronic components so that the photosensitive diode is unobstructed. The IR detector from the Smarza kit is an integrated chip with a photocell similar to sensors used for standard remote control detection (such as televisions and DVD players) (Smazra). The IC includes an infrared receiving head, photosensitive diode which senses the IR light transmitted by the remote, and a pre-amplifier filter that converts the IR light into an electrical signal (Pattabiraman). A model of the IR detector is shown below in figure 3. The transmitting remote control associated with the receiver module emits a modulated IR signal (which is merely light with a wavelength between 850-1100nm) (Smazra). The IR detector receives power from the Arduino 5V pin, is connected to common ground, and the data reception pin is connected to an Arduino IO pin. The IR remote is powered by a CR2025/160mAH battery (IR remote datasheet).
 
### 3.4 Stepper Motor
To move the elevator up and down, I chose to use a stepper motor. I also considered using a regular DC or servo motor and using additional sensors to confirm the location of the elevator (such as a photoresistor at each floor), however I elected to control and determine the position in the software instead. Stepper motors are electromechanical devices which convert electrical pulses into discrete mechanical movement using a series of electromagnetic coils (UNL2003 datasheet). The center shaft has a series of magnets mounted on it, and the coils surrounding the shaft are alternately given current or not, creating magnetic fields which repulse or attract the magnets on the shaft, causing the motor to rotate (Tigoe). The sequence of the applied pulses is directly related to the direction of motor shafts rotation, and the speed of the motor shafts rotation is directly related to the frequency of the input pulses (UNL2003 datasheet). The stepper motor included in the Smarza kit is the 28BYJ-48 four phase motor with a speed variation ratio of 1/64 and a stride angle 5.625°/64 (Stepper motor datasheet).  To drive the stepper motor I used the ULN2003 stepper motor driver board and breadboard power supply module with a 9V battery to limit current being drawn from the Arduino. The motor driver utilizes seven darlington transistor drivers (UNL2003 datasheet). The stepper motor leads are connected to the output of the transistor array on the motor driver chip and the common ground, the input pins on the transistor array are connected to Arduino IO pins, and the chip is powered by the 9V battery connected to the breadboard power supply module. 
 
### 3.5 Liquid Crystal Display
To display the status of the dollhouse and communicate the data transmission and reception of the IR module I implemented an LCD. Like the IR receiving chip I placed the LCD flush against the cardboard box containing the electrical components so that only the display screen is visible to the user. The LCD is grounded through pin VSS, receives power from the arduino through pin VDD, and the contrast pin Vo is adjusted through a 10kOhm potentiometer. The register select pin, enable pin, and the three state data bus lines (D4-D7) are all connected to Arduino IO pins for high order bi-directional data transfer (LCD datasheet). The read/write pin was grounded as the LCD module always writes the read/write select signal low in this application of writing only. The anode of the LED backlight is connected to the Arduino 5V terminal through a 220 Ohm resistor and the cathode of the LED backlight is grounded. 
 
### 3.6 LEDs
For this project I chose to control all the LEDs on each floor together to simplify the wiring (as I only had so much wire from the kit). Each of the three floors of the dollhouse is prescribed an Arduino IO pin. Each LED anode is connected to common ground and each LED cathode is connected to its respective Arduino IO pin through a resistor ranging from 220 Ohms to 330 Ohms. 
 
### 3.7 Piezo Passive Buzzer
As part of the dollhouse’s alarm system, I implemented a piezo passive buzzer. Passive buzzers use pulse width modulation to drive the buzzer and produce sound. The piezo is connected to an Arduino IO pin and common ground and is placed in the cardboard box on the roof of the dollhouse.
 
## 4.0 Discussion of Program
### 4.1 Overview
I wrote the program to control the dollhouse in the Arduino IDE using Arduino C. The dollhouse is generally controlled by a finite state machine which is implemented in the “loop” of the Arduino program. The complete code is included in appendix A.

### 4.2 Declaration of States and Variables and Inclusion of Libraries
In the beginning portion of the code prior to the setup I declare the constants, variables, and states to be included in the program and include the relevant libraries. There are eight declared states: start, floor1, floor2, floor3, haunted, alarm, error, and nonProgrammedError. I include in the LiquidCrystal.h library and define the pins assigned to the LCD, I include the IRremote.h library, define the pin assigned to the IR receiver, and create a variable “IR” which will store the data transmitted by the IR module. Next I include the Stepper.h library, define the steps per revolution as 2048 (per the stepper motor datasheet), define the pins assigned to the motor driver input, define the constant “dist,” which is the number of steps the motor must take for the elevator to travel one floor, and create two variables “distTracker” and “movement” which are used in the “Haunted House” mode to return the elevator to the correct location upon exiting the haunted state. I then define the pins used for the ultrasonic sensor, constant “thresh” which is the threshold value for the alarm system, and create the variable “cm” which is the distance the ultrasonic sensor calculates. The final definitions and inclusions are the TonePlayer.h library for the piezo buzzer, the tones for the alarm system, the Arduino IO pin for the piezo, and the Arduino IO pins for the three floors of LEDs.

### 4.3 Setup
The setup is relatively straightforward. I assign the initial state and previous states to “start,” assign the IR data to 0, assign the movement and distance tracker for the elevator both to zero, declare the relevant pins on the Arduino to inputs or outputs, begin the serial monitor at a baud rate of 9600, enable the IR module, and begin the LCD display.

### 4.4 Loop
### 4.4.1 Ultrasonic and IR Sensors and Printing States
I begin the loop by printing the state and previous state to the serial monitor for debugging and quality assurance purposes. Then, using the IR.remote library, the results from the IR module are decoded and I assign a value to the variable IR to be used in transitioning states in the FSM. As the only relevant buttons on the remote are 0, 1, 2, 3, and 6, if any data is received from the IR module but does not match these button then the IR value is assigned to 10 and I consider these values to be misread data, as ideally the user is not pushing any buttons besides 0, 1, 2, 3, or 6. The value being read from the IR module is printed to the serial monitor after it is decoded. Following the IR decoding and printing, the ultrasonic sensor is implemented according to the timing diagram discussed in section 3.2. The trigger pin is held low for two microseconds, sent high for 10 microseconds, then pulled low while the variable “cm” is assigned the value coming in from the echo pin. This value is then converted into centimeters and printed to the serial monitor. This code was modified from the example provided in the Smarza tutorial.

### 4.4.2 Alarm System
After the IR value and ultrasonic sensor distance are updated and printed to the serial monitor, the loop begins the FSM. Encapsulating the complete FSM is the alarm system, which begins with a simple if statement. If the most recent value calculated from the ultrasonic sensor reading is greater than the predefined threshold (ie. if the alarm is not triggered) the program enters a switch statement which takes it to either the start, floor1, floor2, floor3, haunted house, or error state. Otherwise (ie. if the alarm is triggered), the state is set to “alarm,” the LCD prints “INTRUDER ALERT,” the LEDs flash for 500 milliseconds each, the alarm tones play for 500 milliseconds each, and the elevator moves to the third floor (where the alarm is located). The stepper motor moves the elevator to the third floor based on its previous state. The dollhouse stays in this alarm state until the alarm is no longer triggered (ie. the ultrasonic distance is less than the threshold value) and then the dollhouse state is set to floor3 as the elevator has already been moved to the third floor. 

### 4.4.3. Finite State Machine
If the alarm is not triggered, the dollhouse enters the switch statement. At the beginning of each new case statement, the previous state is updated to be the current state. 
Upon start up the state is assigned to “start,” in which the LCD prints “Welcome to the Dollhouse!” and all the LEDs are written high and the elevator is at the ground floor. If the IR module reads that button 0 was pushed, the dollhouse remains in the start state. If it reads a 1, the state changes to state 1. If it reads a 2, the stepper motor takes “dist” number of steps to move up one floor and the state is assigned to floor2. If it reads a 3, the stepper motor takes “dist” times two number of steps to move up two floors and the state is assigned to floor3. If the user pushes any other button the state is assigned to “error.” For a robust implementation, there is also an “else” circumstance in which the state is assigned to “nonProgrammedError.” 
The next state programmed after the start state is “floor1.” When the dollhouse state is at floor1, the LCD prints “Floor 1: Kitchen & Patio,” the first floor LEDs are high, and the second and third floor LEDs are low. If the IR value remains 1 the state remains at floor1, otherwise the state changes follows the same logic as the start state, with the elevator moving if necessary and the state value being reassigned.
The next state programmed is “floor2.” When the dollhouse state is equal to floor2, the LCD prints “Floor 2: Lounge Area,” the second floor lights are high, and the first and third floor LEDs are low. Using the IR remote the user can once again change floors similar to when in the start and first floor states, with the elevator moving positive “dist” steps to go to floor 3 or negative “dist” steps to go to floor 1 or to the start state. Floor 2 also has the option to enter the “Haunted House” mode by the user pushing button 6 on the IR remote.
The next programmed state is “floor3.” When the dollhouse state is at floor3, the LCD prints “Floor 3: Bedroom,” the third floor LEDs are high, and the first and second floor LEDs are low. The state is once again changed by changing the value of IR using the infrared remote, and to move between floors the stepper motor takes negative “dist” steps to move down to floor 2 and negative “dist” times two to move to floor 1.
The next state programmed is the “error” state. When the dollhouse state is assigned to “error,” all the LEDs are written low and the LCD prints “Could not read data.” To exit the error state, the user must enter the current floor they are at (ie. if the elevator is at the first floor then the previous state is either “floor1” or “start” then the user must push button 1). This will send the FSM back to the previous state. If the user pushes a button that is not the state they are on, the LCD prompts them to “Select the floor you are on” until they do so. This troubleshoots any errors caused by the IR module wrongly interpreting signals from the IR remote. 
The final state programmed in the FSM is the “Haunted House” mode. While in haunted mode, the LCD prints “~Spooky Mode~,” the SpookyElevator() function is called which causes the elevator to pseudorandomly travel up and down, and the SpookyLEDs() function is called which causes the LEDs to pseudorandomly blink on and off by floor. To leave the haunted house mode, the user must request to return to floor 2 by pushing button 2 on the IR remote, at which point the stepper motor will take the negative number of steps it has “randomly” taken so far (tracked in the SpookyElevator function) and the state is then assigned to floor2.

### 4.5 External Functions
### 4.5.1 “Spooky Elevator”
The SpookyElevator() function called in the “Haunted House” mode in the FSM has the stepper motor take a number of steps “movement” which is generated by the random() function. The limits on the random function are “-dist/5” and “dist/5,” which denotes traveling up or down a maximum of one fifth the distance to travel one floor. The total number of steps the motor takes is tracked by the “distTracker” variable so that the elevator can return to its proper floor 2 position when exiting haunted house mode. 

### 4.5.2 “Spooky LEDs”
The SpookyLEDs() function, also called in the “haunted” state of the dollhouse, alternates writing one pseudo-random floor of LEDs high then another pseudo-random floor of LEDs low for a pseudo-random amount of time between 50 and 500 milliseconds. This sequence occurs three times. The “random” floor of LEDs selected to be written high or low is made possible by the fact that the Arduino pins assigned to the floors of LEDs are pins 6, 7, amd 8, so the parameters of the random function are 6 and 9.

## Conclusion
This project was an engaging application of the Smarza starter kit and could be used as a children’s toy or a demonstration of home automation. Given the constraints of working from home, I still found working through this project to be educational and an entertaining way to apply programming skills and circuit theory.

## References
Stepper motor operation: http://www.tigoe.com/pcomp/code/circuits/motors/stepper-motors/

Stepper motor datasheet: http://eeshop.unl.edu/pdf/Stepper+Driver.pdf

Ultrasonic Sensor: https://mega.nz/#F!F1gj0Y7L!vrf91AD2b5OowYc43dSR7Q!c0Y2DC5I

Ultrasonic Sensor Data Sheet: https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf

Infrared Remote Control Tutorial:https://mega.nz/folder/F1gj0Y7L#vrf91AD2b5OowYc43dSR7Q/folder/k5YAHQAS

How the IR works: https://www.circuitbasics.com/arduino-ir-remote-receiver-tutorial/

IR remote data sheet: https://www.engr.colostate.edu/ECE251/Labs/Independent%20Projects/Datasheets/IR%20Remote%20Control.pdf

Piezo Speaker Library: https://arduino.stackexchange.com/questions/33137/how-to-fix-compilation-error-for-tone-using-same-timer-as-other-function

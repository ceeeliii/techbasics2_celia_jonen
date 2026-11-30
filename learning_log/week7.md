# Week 7 – DC Motors, Transistors & Relays

I wasn't in class this week, so I went through the slides at home and wrote down some points that I thought were important. 

## What I learned
- **DC motors** are used in toy cars, robots and fans
- There are brushed and brushless motors -->  Gear motors are slower but more powerful
- I compared the three motor types:
  - **Servo:** high torque at low speed, good for low-speed, high-precision tasks
  - **Stepper:** high precision, good at dynamic tasks with speed changes
  - **DC motor:** high speed, good for high-speed applications
- An Arduino pin can't power a motor directly (not enough current). That's why we need a transistor as a switch between the Arduino and the motor
- A **transistor** switches or amplifies signals. A small current at the base controls a bigger current between collector and emitter. The two types (NPN/PNP) differ in the direction of the current. 
- A **diode** goes between + and − of the motor. It protects the electronics from voltage spikes that the motor createss
- A DC motor can be controlled with `digitalWrite()` (on/off) or with `analogWrite()` (speed with PWM)
- The motor needs a duty cycle of about **100/255** to start turning.
  --> If it has trouble starting at low speed, a short kick at full power helps
- A **potentiometer** with `analogRead()` and `map()` can control the motor speed
- **Button as a toggle switch:** the button and the on/off state have to be separate variables; the state is saved in a variable (like my `flowerOpen` idea), and each press flips it)
- with one transistor it's hard to change the direction of the motor. For that I need a **motor controller (H-bridge)**, for example L293D, L298N, TB6612FNG or DRV8833. They need a stable power supply or a LiPo battery, and a 9V battery doesn't work so well
- A **MOSFET** is a switch for high-power DC loads, and it's controlled by voltage
- A **relay** is an electromechanical switch that completely separates the control circuit from the load. That's good for safety, especially with AC or 220V. It's slower than a transistor
- Comparison of switches:
  - Transistor: fast, current-controlled, for low-power DC
  - MOSFET: fast, voltage-controlled, for high-power DC
  - Relay: slow, fully disconnected, for AC
- The art example on the slides (Piecework Orchestra by Torsten Lauschmann) showed me that motors and relays can also be used for art installations

## What I struggled with
- Understanding how the transistor works and which leg is which
- Seeing the difference between transistor, MOSFET and relay
- Not fully being able to build the circuits with the missing party (espaecially at home alone!!) 

## What I want to focus on 
- my final project (starting to create the first prototype, figuring out the code and which elements I need) 

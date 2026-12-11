# Week 8 – Project Inspirations, Final Project Process 

I wasn't in class this week, so I went through the slides at home and also started working on my final project which I have decided on earlier (The Origami Flower) :) 

## What I learned from the slides
- The slides showed project inspirations in different areas: LEDs (LED stripes, NeoPixel, LED matrix, cube), sound (instruments, synthesizers, sensor → sonification), sensors and motors, game interfaces and displays
- There are other cool sensors I haven't used yet, like a Hall effect sensor (magnets), a stretch sensor, a heart rate sensor and the    MPU6050 (accelerometer and gyroscope for motion)
- Strategies for the final project:
  - multiply one simple setup
  - build a simple mechanism with a polished presentation (deco, casing)
  - use technology in a creative way (e.g. as I plan to do with changing light, making a connection between the paper and technical setup)
  - add technical complexity, but not too many new things at once

    Just notes for me to keep in mind: 
- The process for the project: brainstorm, research reference projects, write a component list, plan the power supply, test every component on its own, plan the pin usage, build a prototype, iterate, finalize (casing) and document everything
- The final project is graded on technical skills, documentation (photos, process, iterations), creativity and a demo video
- **Serial communication** lets the Arduino and Python talk to each other. There are two directions: inputs from the Arduino go into a Python/Pygame interface, or Python sends commands that the Arduino turns into light, sound or movement
- To use it, I need the **pyserial** library, and I have to find out which **port** the Arduino uses (it changes if I use another USB port)
- Only one program can use the serial connection at a time -> The Serial Monitor in the Arduino IDE has to be closed when Python is connected
- The **DHT11** is a temperature and humidity sensor (0–50 °C, ±2 °C accuracy; 20–80 % humidity, ±5 %). It needs the DHT sensor library by Adafruit and connects with +5V, GND and one digital pin

## What I did for my final project
- I decided on my idea: an **interactive origami flower** that opens when a hand comes close and closes when the hand moves away
- I chose the components: Arduino Uno, HC-SR04 ultrasonic sensor and an SG90 servo
- I started my project pitch presentation in Canva
- I thought about the mechanism: a thread from the petals to the servo arm.

## What I struggled with
- Understanding how Python and Arduino communicate without having tried it myself


## What I want to try next
- fold a first Origami Flower Sample
- Build the circuit with the sensor and the servo and test both separately
- maybe try serial communication with Python later, if it fits my project

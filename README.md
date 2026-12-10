# Fire-Fighting Robot

A collaborative diploma project completed by a group of four. The robot uses an Arduino Uno, three flame sensors, an MQ2 gas sensor, motor driver, servo-mounted water outlet, water pump, and SIM800L module to detect fire, move toward it, spray water, and send an alert.

## Project files

- `src/Fire_Fighting_Bot.ino` — Arduino sketch from the supplied code text file. The package contains one copy of the sketch; the second supplied text file had the same contents.
- `assets/fire-fighting-robot-prototype.png` — photo of the completed robot.
- `assets/circuit-diagram.png` — supplied circuit diagram image.
- `assets/flame-sensor-flowchart.png` — flowchart extracted from the report.
- `assets/robot-sensor-layout.png` — sensor placement illustration extracted from the report.
- `assets/flame-sensor-module.jpg`, `assets/robot-wheel.jpg`, and `assets/connecting-wires.jpg` — selected component images from the report.

## Hardware described in the report and supplied circuit image

Arduino Uno, three flame sensors, SG90 servo, L293D motor driver, mini DC submersible pump, four-wheel robot chassis, container, and connecting wires. The supplied circuit image also labels an MQ2 sensor, SIM800L GSM module, relay, and voltage regulator.

The code text uses analog inputs A0-A2 for the sensors, pins 2, 3, 7, and 8 for the motors, and pins 12 and 13 for the pump/fan outputs. Separate IDE screenshots supplied with the project show a different firmware draft using digital sensors, a servo, and a SIM800L. This repository uses the complete code text file; verify which version matches the physical robot before wiring or running it.

## Setup

1. Open `src/Fire_Fighting_Bot.ino` in Arduino IDE.
2. Check the pin assignments and sensor thresholds against the physical build.

## Source notes

The source file is provided as text rather than an `.ino` file. It contains the original analog-sensor control logic and uses pin 13 for a fan output, although the report primarily describes a pump. The source and circuit diagram appear to represent different build revisions. Review them against the working project before use. The report and screenshots describe a student prototype; they do not establish performance in real fire conditions.

The submitted report contains student names and ID numbers, so the full PDF is not included in this public-ready project package. The project images and technical content needed to describe the build are included instead.

## Safety

This prototype is not a certified fire-safety device. Keep it away from people and valuable equipment during tests. Use a suitable low-voltage water system, isolate electronics from water, and supervise all testing.


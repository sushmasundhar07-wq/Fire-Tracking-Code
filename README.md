# Flame Tracking and Fire Suppression System

## Project Overview

The Flame Tracking and Fire Suppression System is an Arduino-based project designed to detect a flame, identify its direction, and automatically control a fan or pump mechanism toward the detected flame.

The system uses a flame sensor mounted on a scanning servo motor to monitor the surrounding area. When a flame is detected, the scanning stops, the second servo turns toward the flame, and a relay activates the connected fan or pump.

When no flame is detected, the fan or pump remains OFF, and the scanning servo resumes its movement to search for a flame.

This project demonstrates the concept of automatic flame detection, directional tracking, and fire suppression using Arduino and electronic components.

## Features

- Automatic flame detection using an analog flame sensor.
- Continuous left-to-right scanning using a servo motor.
- Automatic flame direction tracking.
- Fan or pump activation through a relay module.
- Automatic scanning resumes when the flame is no longer detected.
- Adjustable flame detection threshold.
- Serial Monitor output for monitoring flame sensor readings and system status.

## Hardware Requirements

| Component | Purpose |
|---|---|
| Arduino UNO R4 Minima | Main controller |
| Analog flame sensor | Detects flame |
| Servo motor 1 | Scans the surrounding area |
| Servo motor 2 | Directs the fan or pump |
| Relay module | Controls the fan or pump |
| DC fan or pump | Fire suppression mechanism |
| External power supply | Powers motors and other components as required |
| Jumper wires | Electrical connections |

## Software Requirements

- Arduino IDE
- Arduino Servo library
- Arduino UNO R4 Minima board support package

## Circuit Connections

| Component | Arduino Pin |
|---|---|
| Flame sensor analog output | A0 |
| Scanning servo signal | D9 |
| Fan/pump direction servo signal | D10 |
| Relay module input | D8 |

Connect the power and ground pins of the flame sensor and servo motors according to their operating voltage requirements.

**Important:** Use a suitable external power supply for the servo motors and fan or pump. Connect the external supply ground to the Arduino ground. Do not power a high-current fan or pump directly from an Arduino pin.

## Working Principle

### 1. Flame Detection

The flame sensor continuously provides an analog reading to the Arduino through pin A0.

The program compares the sensor reading with a predefined threshold of 500.

- If the reading is greater than 500, the system considers a flame detected.
- If the reading is 500 or below, the system considers no flame detected.

The threshold can be adjusted according to the sensor and testing conditions.

### 2. Automatic Scanning

When no flame is detected, the scanning servo moves gradually between 20° and 160°.

The servo reverses its direction when it reaches either limit, allowing the sensor to scan the surrounding area continuously.

### 3. Flame Tracking

When a flame is detected, the scanning servo stops at its current position.

The second servo moves to the same angle, directing the connected fan or pump toward the detected flame.

### 4. Fan or Pump Activation

The Arduino activates the relay module when a flame is detected.

The relay switches ON the connected fan or pump. When the flame is no longer detected, the relay switches OFF, and scanning resumes.

## System Workflow

1. Start the Arduino system.
2. Initialize the flame sensor, servo motors, and relay.
3. Scan the surrounding area using the first servo motor.
4. Read the flame sensor value.
5. Check whether the sensor reading exceeds the threshold.
6. If a flame is detected, stop scanning and direct the second servo toward the flame.
7. Activate the relay to switch ON the fan or pump.
8. If no flame is detected, switch OFF the relay and continue scanning.
9. Repeat the process continuously.

## Installation and Setup

### Step 1: Clone the Repository

Open the terminal in VS Code and run:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

Replace the repository URL with your actual GitHub repository URL.

### Step 2: Open the Project

Open the downloaded project folder in Arduino IDE or VS Code.

### Step 3: Install the Required Library

Open Arduino IDE and install the Servo library if it is not already available.

### Step 4: Connect the Components

Connect the flame sensor, servo motors, and relay module according to the circuit connections described above.

### Step 5: Upload the Code

1. Connect the Arduino UNO R4 Minima to your computer using a USB cable.
2. Open the Arduino sketch.
3. Select **Arduino UNO R4 Minima** under Tools → Board.
4. Select the correct COM port.
5. Upload the code to the Arduino.

### Step 6: Monitor the System

Open the Serial Monitor and set the baud rate to 115200.

The Serial Monitor displays flame detection messages, sensor readings, servo angles, and fan status.

## Configuration

The following values can be modified in the Arduino sketch:

| Variable | Description | Default Value |
|---|---|---|
| `flameThreshold` | Flame detection threshold | 500 |
| `PAN_MIN` | Minimum scanning angle | 20° |
| `PAN_MAX` | Maximum scanning angle | 160° |
| `SCAN_SERVO_PIN` | Scanning servo pin | 9 |
| `FAN_SERVO_PIN` | Fan/pump servo pin | 10 |
| `RELAY_PIN` | Relay control pin | 8 |

The flame threshold depends on the sensor model, lighting conditions, and distance from the flame. Test the sensor readings and adjust the threshold accordingly.

## Applications

- Educational Arduino and embedded systems projects.
- Demonstration of automatic flame detection.
- Servo-based object tracking.
- Basic fire suppression automation concepts.
- Robotics and sensor-based automation experiments.

## Limitations

- The system uses a fixed threshold for flame detection.
- The flame sensor has a limited detection range and field of view.
- The system does not distinguish between different types of fire.
- The fan or pump direction depends on the servo motor's mechanical alignment.
- The current implementation does not include a fire alarm, smoke sensor, or emergency notification system.
- The system uses simple sensor threshold logic rather than advanced flame recognition.

## Future Enhancements

- Add a smoke sensor for improved fire detection.
- Integrate a buzzer for an audible fire alert.
- Add an LCD display to show sensor readings and system status.
- Implement more accurate flame direction tracking.
- Add wireless monitoring using Wi-Fi or Bluetooth.
- Improve flame detection using filtering and calibration.
- Introduce safety features such as manual override and emergency shutdown.

## Safety Disclaimer

This project is intended for educational and experimental purposes only.

The system is not a certified fire safety device and must not be used as a replacement for professional fire detection or fire suppression equipment.

Test the system only under controlled conditions and never use an actual fire for testing. Use a safe flame simulation or appropriate sensor test method.

## License

This project is available for educational and personal use. You may modify and extend the code for learning and experimentation.

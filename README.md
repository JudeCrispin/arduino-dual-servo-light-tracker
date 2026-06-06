# ☀️ Dual Servo Light Tracking System Using Arduino

An Arduino-based light tracking system that automatically adjusts servo motor positions according to the direction of the strongest light source.

This project uses two LDR (Light Dependent Resistor) sensors to detect light intensity and controls two SG90 servo motors to track the light source in real time.

The second servo moves in the opposite direction of the first servo, making it suitable for robotic mechanisms, solar panel tracking demonstrations, and smart positioning systems.

---

# 📌 Features

* ☀️ Automatic light source tracking
* 🔄 Real-time servo movement
* ↔️ Left and right light detection
* 🎯 Center alignment when both sensors receive equal light
* ⚙️ Opposite servo synchronization
* 🔋 Low-cost implementation
* 🎓 Ideal for embedded systems and automation learning

---

# 🛠️ Hardware Requirements

## Components Used

* Arduino Uno
* 2 × LDR Sensors
* 2 × SG90 Servo Motors
* Breadboard
* Jumper Wires
* USB Cable
* Light Source (Flashlight or Lamp)

---

# ⚙️ Working Principle

Two LDR sensors are positioned on opposite sides.

The Arduino continuously monitors both sensors:

### Light Detected on Left Sensor

* Servo 1 rotates to 45°
* Servo 2 rotates to 135°

### Light Detected on Right Sensor

* Servo 1 rotates to 135°
* Servo 2 rotates to 45°

### Equal Light on Both Sensors

* Servo 1 remains at 90°
* Servo 2 remains at 90°

This enables the system to follow the direction of the incoming light source.

---

# 🔌 Circuit Connections

## LDR Sensors

| Component        | Arduino Pin |
| ---------------- | ----------- |
| Left LDR Output  | D7          |
| Right LDR Output | D3          |
| VCC              | 5V          |
| GND              | GND         |

---

## Servo Motors

### Servo 1

| Servo Pin | Arduino Pin |
| --------- | ----------- |
| Signal    | D9          |
| VCC       | 5V          |
| GND       | GND         |

### Servo 2

| Servo Pin | Arduino Pin |
| --------- | ----------- |
| Signal    | D10         |
| VCC       | 5V          |
| GND       | GND         |

---

# 📂 Project Structure

```text
Dual-Servo-Light-Tracker/
│
├── LightTracker.ino
├── circuit.png
├── Output_video.mp4
│
├── README.md
└── LICENSE
```

---

# ▶️ How to Run the Project

## Step 1 — Assemble the Circuit

Connect the LDR sensors and servo motors according to the circuit diagram.

---

## Step 2 — Open Arduino IDE

Connect Arduino Uno using a USB cable.

---

## Step 3 — Upload the Code

1. Select Arduino Uno board.
2. Select the correct COM port.
3. Upload the sketch.

---

## Step 4 — Test the System

Use a flashlight or mobile torch:

* Shine light on the left sensor.
* Observe servo movement.
* Shine light on the right sensor.
* Observe opposite movement.
* Illuminate both sensors equally to center the servos.

---

# 🎯 Servo Movement Logic

| Left LDR | Right LDR | Servo 1 | Servo 2 |
| -------- | --------- | ------- | ------- |
| LOW      | HIGH      | 45°     | 135°    |
| HIGH     | LOW       | 135°    | 45°     |
| LOW      | LOW       | 90°     | 90°     |
| HIGH     | HIGH      | 90°     | 90°     |

---

# 🧠 Algorithm

1. Read left LDR status.
2. Read right LDR status.
3. Compare sensor values.
4. Determine light direction.
5. Move Servo 1 toward the light source.
6. Move Servo 2 in the opposite direction.
7. Repeat continuously.

---

# 📸 Demonstration

## Hardware Setup

(Add image here)

---

## Left Light Detection

(Add image here)

---

## Right Light Detection

(Add image here)

---

## Center Position

(Add image here)

---

# 🚀 Applications

* Solar Panel Tracking
* Smart Lighting Systems
* Robotics
* Light Following Robots
* Embedded Systems Projects
* STEM Education

---

# 🔮 Future Enhancements

* Analog LDR readings for smoother tracking
* Dual-axis solar tracking
* LCD status display
* IoT monitoring using ESP32
* Mobile app control
* Automatic calibration

---

# 📜 License

This project is intended for educational, academic, and research purposes.

---

⭐ If you find this project useful, please consider starring the repository.

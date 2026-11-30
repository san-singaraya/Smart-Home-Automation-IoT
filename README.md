# 🏠 Smart Home Automation using IoT

## 📌 Project Overview

**Smart Home Automation** is an IoT-based embedded system designed to monitor environmental conditions and provide basic smart-home alerts.

The system uses an **Arduino UNO** as the main controller. It monitors:

- 🌡️ Temperature
- 💧 Humidity
- 💡 Light intensity
- 🚶 Motion detection

The collected sensor information is displayed on a **16×2 I2C LCD** and transmitted through the Serial Monitor in **JSON format**.

The system also uses RGB-style LED indicators and a buzzer to provide alerts.

---

## 🎯 Objectives

The main objectives of this project are:

1. Monitor temperature and humidity.
2. Detect human motion.
3. Measure surrounding light intensity.
4. Display sensor information on an LCD.
5. Provide visual temperature indication using LEDs.
6. Generate an alarm when motion is detected in darkness.
7. Send sensor readings through Serial communication.
8. Implement a basic power-saving mode.
9. Simulate the complete system using Wokwi.

---

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| Arduino UNO | Main controller |
| DHT22 | Temperature and humidity sensing |
| PIR Motion Sensor | Motion detection |
| LDR / Photoresistor | Light intensity detection |
| 16×2 I2C LCD | Display sensor information |
| Red LED | High-temperature indication |
| Green LED | Normal-temperature indication |
| Blue LED | Low-temperature indication |
| Buzzer | Motion/darkness alarm |
| 220Ω Resistors | LED current limiting |
| Jumper Wires | Circuit connections |

---

## 💻 Software & Technologies

- Arduino IDE
- C/C++
- Wokwi Simulator
- ArduinoJson
- LiquidCrystal I2C
- DHT Sensor Library

---

## 🔌 Pin Configuration

| Component | Arduino UNO Pin |
|---|---|
| DHT22 | D2 |
| PIR Sensor | D3 |
| Red LED | D4 |
| Green LED | D5 |
| Blue LED | D6 |
| Buzzer | D7 |
| LDR | A0 |
| LCD SDA | A4 |
| LCD SCL | A5 |

---

## ⚙️ Working Principle

The system continuously reads data from the connected sensors.

### 1. Temperature & Humidity

The DHT22 sensor measures:

- Temperature
- Humidity

The values are displayed on the LCD.

### 2. Light Detection

The LDR measures the surrounding light level.

The analog value is converted into a percentage for display and Serial communication.

### 3. Motion Detection

The PIR sensor detects human movement.

When motion is detected, the system updates the motion status.

### 4. Temperature LED Indication

The LEDs indicate the temperature condition:

| Temperature | LED |
|---|---|
| Above 30°C | 🔴 Red |
| 20°C – 30°C | 🟢 Green |
| Below 20°C | 🔵 Blue |

### 5. Security Alarm

If:

- Motion is detected
- AND the light level is low

the buzzer is activated as an alert.

### 6. LCD Display

The LCD displays information such as:

```text
Temp: XX C
Light: XX%
```

### 7. Serial JSON Data

The system sends sensor information through Serial communication in JSON format.

Example:

```json
{
  "temperature": 27.5,
  "humidity": 60.2,
  "lightLevel": 75,
  "motionDetected": true
}
```

### 8. Power Saving

When no motion is detected for a certain period, the LCD backlight is turned off.

When motion is detected again, the LCD backlight is restored.

---

## 🔄 System Flow

```text
        ┌─────────────────┐
        │   Arduino UNO   │
        └────────┬────────┘
                 │
      ┌──────────┼──────────┐
      │          │          │
      ▼          ▼          ▼
    DHT22       PIR        LDR
      │          │          │
      └──────────┼──────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Sensor Processing│
        └────────┬────────┘
                 │
        ┌────────┼─────────┐
        │        │         │
        ▼        ▼         ▼
       LCD      LEDs     Buzzer
        │
        ▼
   Serial JSON Data
```

---

## 📂 Project Structure

```text
Smart-Home-Automation-IoT/
│
├── sketch.ino
├── diagram.json
├── libraries.txt
├── wokwi-project.txt
└── README.md
```

---

## ▶️ How to Run the Project

### Option 1 – Wokwi

1. Open Wokwi.
2. Create an Arduino UNO project.
3. Add the required components.
4. Copy the contents of `sketch.ino`.
5. Copy the contents of `diagram.json`.
6. Add the required libraries.
7. Start the simulation.

### Option 2 – Arduino IDE

1. Install Arduino IDE.
2. Select **Arduino UNO** as the board.
3. Install the required libraries.
4. Connect the hardware according to the pin configuration.
5. Upload `sketch.ino`.
6. Open the Serial Monitor.

---

## 📚 Required Libraries

The project uses:

```text
LiquidCrystal I2C
DHT sensor library
ArduinoJson
```

---

## 🌐 Wokwi Simulation

Wokwi project:

https://wokwi.com/projects/476312070349180929

---

## 🚀 Future Improvements

The project can be extended with:

- ESP32 instead of Arduino UNO
- Wi-Fi connectivity
- Mobile application
- Cloud dashboard
- MQTT communication
- Remote appliance control
- Automatic lighting
- Smart fan control
- Firebase integration
- Real-time notifications
- Energy monitoring
- Voice control

---

## 👨‍💻 Project Type

**Domain:** Embedded Systems / IoT

**Platform:** Arduino UNO + Wokwi

**Project:** Smart Home Automation

**Simulation:** Wokwi

---

## ⭐ Key Features

- ✅ Temperature monitoring
- ✅ Humidity monitoring
- ✅ Light monitoring
- ✅ Motion detection
- ✅ LCD display
- ✅ LED status indication
- ✅ Darkness + motion alarm
- ✅ JSON Serial output
- ✅ Basic power-saving mode
- ✅ Wokwi simulation

---

## 📜 License

This project is created for educational and learning purposes.

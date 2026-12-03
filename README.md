# VMS
VMS – Vessel Monitoring System

📌 Project Overview

The Vessel Monitoring System (VMS) is an IoT-based project designed to monitor vessel location and improve maritime safety. It uses an ESP32 microcontroller to process simulated GPS data and detect boundary violations and emergency situations.

🎯 Objectives

- Monitor vessel location using simulated GPS coordinates.
- Track vessel speed.
- Detect restricted boundary violations.
- Provide emergency alerts using an SOS button.
- Display real-time monitoring information.

🛠️ Components Used

- ESP32 Development Board
- 20×4 LCD Display
- Green, Yellow and Red LEDs
- Buzzer
- Push Button
- Resistors
- Potentiometer

💻 Technologies Used

- Embedded C++
- Arduino IDE
- ESP32
- Wokwi Simulator

⚙️ Working Principle

1. ESP32 receives simulated GPS coordinates.
2. Vessel location and speed are displayed on the LCD.
3. The system checks whether the vessel crosses the configured boundary.
4. A warning is generated when a boundary violation occurs.
5. Pressing the SOS button activates the emergency alert.
6. LEDs and buzzer indicate the vessel's safety status.

🚦 Alert Indications

Indicator| Meaning
Green LED| Safe Condition
Yellow LED| Boundary Warning
Red LED| SOS Emergency
Buzzer| Alert Sound

🔌 Simulation

This project is simulated using Wokwi.

Simulation Link: Add your Wokwi project URL here.

🚀 Future Enhancements

- Real-time NavIC/GPS integration.
- AI-based vessel anomaly detection.
- IoT cloud monitoring.
- Real-time collision warning.
- Mobile application integration.

👨‍💻 Project Status

Basic ESP32-based VMS prototype with simulated GPS tracking and safety alerts.

---

Note: GPS data is simulated for demonstration purposes. Actual NavIC integration and AI-based monitoring are future enhancements.

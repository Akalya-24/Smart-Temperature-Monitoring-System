# Smart Temperature Monitoring and Alert System Using Arduino

## 1. Project Overview

The Smart Temperature Monitoring and Alert System is an Arduino-based IoT-style automation project designed to monitor temperature using a TMP36 temperature sensor.

The system automatically detects temperature changes and provides visual and audio alerts using three LEDs and a buzzer.

It helps users identify normal, warning, and high-temperature conditions easily.

## 2. Objectives

- To monitor temperature continuously using a TMP36 sensor.
- To implement automatic control using IF-ELSE conditions.
- To indicate temperature levels using three LEDs.
- To generate an alert using a buzzer when the temperature is high.
- To display live temperature readings through the Serial Monitor.

## 3. Components Required

| Component | Quantity |
|---|---:|
| Arduino UNO | 1 |
| TMP36 Temperature Sensor | 1 |
| Green LED | 1 |
| Yellow LED | 1 |
| Red LED | 1 |
| Piezo Buzzer | 1 |
| 220Ω Resistors | 3 |
| Breadboard | 1 |
| Jumper Wires | As required |

## 4. Pin Configuration

| Component | Arduino Pin |
|---|---|
| TMP36 Output | A0 |
| Green LED | D2 |
| Yellow LED | D3 |
| Red LED | D4 |
| Buzzer | D13 |

## 5. Working Principle

The TMP36 temperature sensor measures the surrounding temperature and sends an analog signal to the Arduino UNO.

The Arduino converts the sensor reading into temperature in Celsius and checks the value using IF-ELSE conditions.

Based on the measured temperature:

- Below 25°C: Green LED turns ON, indicating normal condition.
- 25°C to 30°C: Yellow LED turns ON, indicating warning condition.
- Above 30°C: Red LED and buzzer turn ON, indicating high-temperature alert.

The temperature and corresponding status are displayed continuously in the Serial Monitor.

## 6. Temperature Conditions

| Temperature Range | LED Indication | Buzzer |
|---|---|---|
| Below 25°C | Green LED | OFF |
| 25°C – 30°C | Yellow LED | OFF |
| Above 30°C | Red LED | ON |

## 7. Circuit Diagram

![Circuit Diagram](circuit.png)

## 8. Simulation Outputs

### Normal Temperature Condition
![Normal Condition](normal.png)

### Warning Temperature Condition
![Warning Condition](warning.png)

### High Temperature Alert
![High Temperature](high_temperature.png)

## 9. Software Used

- Tinkercad Circuits
- Arduino IDE
- Embedded C/C++ Programming

## 10. Applications

- Temperature monitoring systems
- Smart home automation
- Industrial temperature alerts
- Electronic equipment monitoring
- Basic environmental monitoring

## 11. Conclusion

The Smart Temperature Monitoring and Alert System successfully demonstrates sensor-based automation using Arduino UNO and a TMP36 temperature sensor.

The system identifies different temperature conditions using LEDs and provides an audio alert during high-temperature conditions.

This project demonstrates the practical application of sensors, conditional statements, automation, and real-time monitoring.

## 12. Author

Developed as part of the Embedded Systems and IoT Internship - Task 3.

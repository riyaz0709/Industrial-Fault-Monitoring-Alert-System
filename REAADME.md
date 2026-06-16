# Industrial Fault Monitoring and Alert System

## 📌 Project Overview

The Industrial Fault Monitoring and Alert System is an embedded solution designed to continuously monitor critical industrial parameters such as temperature and gas concentration. The system detects abnormal conditions in real time and immediately sends SMS alerts to authorized personnel using a GSM module.

This project helps improve industrial safety, reduce equipment damage, and minimize downtime by enabling quick response to hazardous situations.

---

## 🚀 Features

- Real-time Temperature Monitoring
- Gas Leakage Detection
- Automatic Fault Identification
- GSM-Based SMS Alert System
- Continuous Monitoring
- Low-Cost Industrial Safety Solution
- Remote Notification Capability

---

## 🛠️ Components Used

| Component | Purpose |
|------------|----------|
| Microcontroller (8051/ARM/Arduino) | Main Controller |
| GSM Module (SIM800/SIM900) | SMS Alert Transmission |
| LM35 Temperature Sensor | Temperature Monitoring |
| MQ-2 Gas Sensor | Gas Leakage Detection |
| LCD Display (16x2) | Status Display |
| Power Supply Unit | System Power |
| UART Interface | GSM Communication |
| Connecting Wires | Hardware Connections |

---

## 🔌 Circuit Diagram

```text
      LM35 Sensor
           │
           ▼
     Microcontroller
           │
           ├──────── LCD Display
           │
           ▼
      UART Interface
           │
           ▼
       GSM Module
           │
           ▼
      SMS Alert System

      MQ-2 Gas Sensor
           │
           ▼
     Microcontroller
```

> Add your actual circuit image in the `circuit-diagram/` folder and replace this diagram with the image.

```markdown
![Circuit Diagram](circuit-diagram/circuit.png)
```

---

## ⚙️ Working Principle

1. The microcontroller continuously reads data from the temperature and gas sensors.
2. Sensor values are compared against predefined threshold limits.
3. Under normal conditions, the system displays status information on the LCD.
4. If temperature exceeds the safe limit or gas leakage is detected:
   - A fault condition is generated.
   - Fault details are displayed on the LCD.
   - An SMS alert is sent through the GSM module.
5. The alert message enables maintenance personnel to take immediate action.

---

## 📡 UART Communication

UART (Universal Asynchronous Receiver Transmitter) is used to establish serial communication between the microcontroller and GSM module.

### UART Configuration

| Parameter | Value |
|------------|--------|
| Baud Rate | 9600 bps |
| Data Bits | 8 |
| Stop Bits | 1 |
| Parity | None |

### UART Workflow

```text
Microcontroller
       │
       ▼
UART Transmit
       │
       ▼
GSM Module
       │
       ▼
SMS Alert
```

### Example AT Commands

```c
AT
AT+CMGF=1
AT+CMGS="+919876543210"
Temperature Alert!
```

---

## 📱 GSM Alert Mechanism

The GSM module is responsible for sending SMS notifications whenever a fault is detected.

### Temperature Alert Example

```text
ALERT!
Temperature Exceeded Safe Limit.
Current Temperature: 75°C
```

### Gas Leakage Alert Example

```text
ALERT!
Gas Leakage Detected.
Immediate Inspection Required.
```

### Alert Flow

```text
Sensor Detects Fault
          │
          ▼
Microcontroller Processes Data
          │
          ▼
UART Communication
          │
          ▼
GSM Module
          │
          ▼
SMS Sent to User
```

---

## 🌡️ Sensor Interfacing

### LM35 Temperature Sensor

- Analog temperature sensor
- Output voltage proportional to temperature
- Operating Range: -55°C to 150°C

### MQ-2 Gas Sensor

- Detects LPG, Methane, Smoke, and Combustible Gases
- High sensitivity
- Fast response time

### Sensor Processing

```c
if(temperature > THRESHOLD_TEMP)
{
    sendSMS("Temperature Alert");
}

if(gas_value > THRESHOLD_GAS)
{
    sendSMS("Gas Leakage Detected");
}
```

---

## 📂 Project Structure

```text
Industrial-Fault-Monitoring-System/
│
├── code/
│   ├── main.c
│   ├── gsm.c
│   ├── gsm.h
│   ├── sensor.c
│   └── sensor.h
│
├── circuit-diagram/
│   └── circuit.png
│
├── images/
│   ├── hardware.jpg
│   └── working.jpg
│
├── report/
│   └── project_report.pdf
│
└── README.md
```

---

## 💻 Technologies Used

- Embedded C
- UART Communication
- GSM Technology
- Sensor Interfacing
- Industrial Automation

---

## 📊 Results

### Successfully Achieved

✅ Real-time Temperature Monitoring

✅ Gas Leakage Detection

✅ GSM-Based SMS Notifications

✅ Reliable UART Communication

✅ Industrial Fault Identification

### Benefits

- Improves industrial safety
- Reduces response time during emergencies
- Minimizes equipment damage
- Enables preventive maintenance

---

## 📈 Future Enhancements

- IoT Cloud Monitoring
- Mobile Application Integration
- Wi-Fi Based Notifications
- Data Logging and Analytics
- Multiple Sensor Support
- Remote Device Control
- Predictive Maintenance using AI

---

## 🧠 Skills Demonstrated

- Embedded C Programming
- UART Protocol
- GSM Module Interfacing
- Sensor Integration
- Industrial Automation
- Fault Detection Systems
- Hardware-Software Integration
- Real-Time Monitoring

---

## 📸 Project Images

### Hardware Setup

```markdown
![Hardware Setup](images/hardware.jpg)
```

### System Working

```markdown
![Working Model](images/working.jpg)
```

---

## 👨‍💻 Author

**S. Riyaz Hussain**

Electrical & Electronics Engineer  
Embedded Systems Enthusiast

📧 Email: riyazh2003@gmail.com

🔗 LinkedIn: https://linkedin.com/in/riyaz-hussain-60415929a

---

## ⭐ If you found this project useful, please give it a star!

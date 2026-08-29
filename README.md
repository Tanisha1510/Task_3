<div align="center">

# 💡 Adaptive Smart Lighting System

### Using Arduino Uno, Photoresistor and PIR Motion Sensor

<br>

![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Language](https://img.shields.io/badge/Language-Arduino%20C%2B%2B-blue?style=for-the-badge)
![Simulation](https://img.shields.io/badge/Simulation-Tinkercad-orange?style=for-the-badge)
![Automation](https://img.shields.io/badge/Automation-Smart%20Lighting-yellow?style=for-the-badge)

<br><br>

### INTRODUCTION TO EMBEDDED SYSTEMS & IoT DEVICE DESIGN

### TASK 3: SMART IoT AUTOMATION SYSTEM

<br>

**Submitted By**

## Tanisha Senthil

</div>

<br>

---

# 💡 Project Overview

The **Adaptive Smart Lighting System** is an Arduino Uno-based smart automation project designed to automatically control lighting based on **ambient light conditions** and **human motion detection**.

A **Photoresistor (LDR)** is used to detect the surrounding light intensity, while a **PIR Motion Sensor** detects human movement.

The Arduino Uno processes the sensor inputs using decision-making logic and controls the brightness of the connected light using **PWM (Pulse Width Modulation)**.

Unlike a conventional automatic lighting system that simply switches a light ON or OFF, this system provides **adaptive brightness control** based on environmental conditions and occupancy.

<br>

---

# 🎯 Aim

To design and implement an **Adaptive Smart Lighting System using Arduino Uno** that automatically controls light brightness based on ambient light intensity and motion detection.

<br>

---

# 🚀 Objectives

- To interface a **Photoresistor (LDR)** with Arduino Uno.
- To detect ambient light conditions.
- To interface a **PIR Motion Sensor** for motion detection.
- To implement automated decision-making using **IF/ELSE logic**.
- To control the brightness of a light using **PWM**.
- To reduce unnecessary energy consumption.
- To display sensor readings using the **Serial Monitor**.
- To understand basic smart automation and IoT-style system behavior.

<br>

---

# ⚙️ Components Required

| S.No. | Component | Quantity |
|:---:|:---|:---:|
| 1 | Arduino Uno R3 | 1 |
| 2 | Photoresistor (LDR) | 1 |
| 3 | 10kΩ Resistor | 1 |
| 4 | PIR Motion Sensor | 1 |
| 5 | Bulb / LED | 1 |
| 6 | Jumper Wires | As Required |

<br>

---

# 🔌 Circuit Connections

## Photoresistor (LDR) Connections

The Photoresistor is connected as a **voltage divider circuit**.

| Connection | Arduino Uno |
|:---|:---:|
| Photoresistor Output | A0 |
| Photoresistor Supply | 5V |
| 10kΩ Resistor | GND |

### Voltage Divider Configuration

```text
5V
 │
[PHOTORESISTOR]
 │
 ├──────── Arduino A0
 │
[10kΩ RESISTOR]
 │
GND
```

<br>

## PIR Motion Sensor Connections

| PIR Pin | Arduino Uno |
| :-----: | :---------: |
|   VCC   |      5V     |
|   GND   |     GND     |
|   OUT   |      D2     |

<br>

## Light Output Connections

| Component     | Arduino Pin |
| :------------ | :---------: |
| 💡 Bulb / LED |   D9 (PWM)  |

<br>

---

# 🧠 Working Principle

The **Photoresistor (LDR)** continuously detects the ambient light intensity and sends an analog signal to the Arduino Uno through pin **A0**.

The Arduino reads this value using its built-in **Analog-to-Digital Converter (ADC)**.

At the same time, the **PIR Motion Sensor** detects the presence of movement and provides a digital HIGH or LOW signal to the Arduino through pin **D2**.

The Arduino processes both sensor inputs using **IF/ELSE decision-making logic**.

Based on the environmental conditions, the system automatically adjusts the light output.

<br>

## 💡 Adaptive Lighting Logic

|      Environment      | Motion Detection |    Light Output    |
| :-------------------: | :--------------: | :----------------: |
| ☀️ Bright Environment |   Any Condition  |       💡 OFF       |
|  🌙 Dark Environment  |  Motion Detected | 💡 FULL BRIGHTNESS |
|  🌙 Dark Environment  |     No Motion    |       💡 DIM       |

<br>

The brightness of the light is controlled using **PWM (Pulse Width Modulation)** through Arduino pin **D9**.

This enables the system to provide adaptive lighting instead of a simple ON/OFF operation.

<br>

---

# 🔄 System Workflow

```text
                    ☀️ Ambient Light
                           │
                           ▼
                  ┌─────────────────┐
                  │  Photoresistor  │
                  │      (LDR)      │
                  └────────┬────────┘
                           │
                           ▼
                    ┌────────────┐
                    │ Arduino Uno│◄──── 🚶 PIR Sensor
                    │            │
                    └──────┬─────┘
                           │
                           ▼
                  💡 Adaptive Lighting
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
            OFF           DIM         BRIGHT
```

<br>

---

# 🔄 Automation Logic

```text
START
   │
   ▼
Read LDR Value
   │
   ▼
Is Environment Bright?
   │
 ┌─YES──────────────► Light OFF
 │
 NO
 │
 ▼
Check PIR Sensor
 │
 ▼
Motion Detected?
 │
 ┌─YES──────────────► Light FULL BRIGHT
 │
 NO
 │
 ▼
Light DIM
 │
 ▼
Repeat
```

<br>

---

# 📷 Circuit Diagram

<br>

<img width="765" height="551" alt="image" src="https://github.com/user-attachments/assets/28313050-844f-4309-af8b-f7f0c1081b8e" />

<br>

---

# 💻 Code

<br>

```cpp
const int LDR_PIN = A0;
const int PIR_PIN = 2;
const int BULB_PIN = 9;

void setup()
{
  pinMode(PIR_PIN, INPUT);
  pinMode(BULB_PIN, OUTPUT);

  Serial.begin(9600);
}

void loop()
{
  int ldrValue = analogRead(LDR_PIN);
  int motionState = digitalRead(PIR_PIN);

  // Display sensor readings
  Serial.print("LDR: ");
  Serial.print(ldrValue);

  Serial.print(" | Motion: ");
  Serial.println(motionState);

  // Bright environment → Light OFF
  if (ldrValue > 700)
  {
    analogWrite(BULB_PIN, 0);
    Serial.println("BRIGHT - LIGHT OFF");
  }

  // Dark environment + Motion → Full Brightness
  else if (motionState == HIGH)
  {
    analogWrite(BULB_PIN, 255);
    Serial.println("DARK + MOTION - LIGHT BRIGHT");
  }

  // Dark environment + No Motion → Dim Light
  else
  {
    analogWrite(BULB_PIN, 80);
    Serial.println("DARK - LIGHT DIM");
  }

  delay(500);
}
```

<br>

---

# 📊 Serial Monitor Output

The Serial Monitor displays the real-time values of:

* Photoresistor (LDR) reading
* Motion detection status
* Current lighting condition

### Example Output

```text
LDR: 850 | Motion: 0
BRIGHT - LIGHT OFF

LDR: 450 | Motion: 1
DARK + MOTION - LIGHT BRIGHT

LDR: 400 | Motion: 0
DARK - LIGHT DIM
```

<br>

<img width="295" height="340" alt="image" src="https://github.com/user-attachments/assets/12710931-8527-4c4c-9bd6-45560982d527" />


<br>

---

# ✨ Features

* 💡 Automatic lighting control
* ☀️ Ambient light sensing
* 🚶 Motion detection
* 🔆 Adaptive brightness control
* ⚡ PWM-based light control
* 🧠 IF/ELSE automation logic
* 📊 Real-time Serial Monitor output
* 🌱 Energy-efficient operation

<br>

---

# 📚 Learning Outcomes

This project demonstrates practical understanding of:

* Embedded systems and automation
* Analog sensor interfacing
* Digital sensor interfacing
* Analog-to-Digital Conversion (ADC)
* IF/ELSE decision-making logic
* PWM (Pulse Width Modulation)
* Sensor-based automation
* Real-time monitoring
* Basic IoT system concepts

<br>

---

# 🚀 Future Enhancements

The system can be further developed by adding:

* 📱 ESP32-based IoT connectivity
* ☁️ ThingSpeak cloud monitoring
* 📊 Blynk IoT dashboard
* ⏱️ Automatic timeout after prolonged inactivity
* 🌆 Multi-zone corridor lighting
* ⚡ Energy consumption monitoring
* 📱 Mobile-based lighting control

<br>

---

# 🛠️ Simulation

The project was designed and tested using:

**🔹 Arduino Uno R3**
**🔹 Tinkercad Circuits**

<br>

---

# 📝 Conclusion

The **Adaptive Smart Lighting System** successfully demonstrates a practical application of embedded automation using Arduino Uno.

The system monitors ambient light using a **Photoresistor (LDR)** and detects human motion using a **PIR Motion Sensor**. Based on these inputs, the Arduino automatically controls the light output using **IF/ELSE decision-making logic** and **PWM-based brightness control**.

The system provides different lighting conditions, including **OFF, DIM, and FULL BRIGHTNESS**, depending on the surrounding environment and motion detection.

This project demonstrates the practical implementation of **sensor interfacing, analog-to-digital conversion, digital input processing, PWM control, automation logic, and real-time monitoring**.

The project can be further enhanced into an **IoT-based smart lighting system** for homes, classrooms, corridors, and other energy-efficient applications.

<br>

# 🔗 Project Links

### 💡 Tinkercad Simulation:

🔗 https://www.tinkercad.com/things/hwnyCcaL7P9-adaptive-lighting-system?sharecode=hIg-wuQDmmxDOJlGokCzCrMIp6BENdJ65bpVUqcpHqM

<br>

### 📂 Project Simulation Working:

🔗(https://drive.google.com/file/d/1dEodT9COCDwnbCDbZun0cakR4kA76TXI/view?usp=sharing)

<br>

---



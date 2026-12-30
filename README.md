# Smart Irrigation System

An Arduino UNO based automatic irrigation system that monitors soil moisture and automatically controls a water pump. It uses a soil moisture sensor, LEDs, and a buzzer to indicate soil conditions and manage irrigation.

## Project Images

### Hardware Setup

![Hardware Setup](Image_1.jpeg)

### Circuit Design

![Tinkercad Circuit](TinkerCad.png)

## About the Project

The system checks the moisture level of the soil using a soil moisture sensor connected to Arduino UNO.

- When the soil is dry, the water pump turns ON.
- When the soil is moist, the water pump turns OFF.
- LEDs and a buzzer indicate the current soil condition.

## Components Used

- Arduino UNO
- Soil Moisture Sensor and Sensor Module
- Red LED
- Green LED
- Resistors
- Transistor
- DC Water Pump
- Buzzer
- Breadboard
- Jumper Wires

## Working

1. The soil moisture sensor detects the moisture level.
2. The sensor sends an analog reading to Arduino through pin A0.
3. Arduino compares the reading with the set threshold.
4. Based on the reading, the pump, LEDs and buzzer are controlled automatically.

| Soil Condition | Pump | Green LED | Red LED | Buzzer |
|---|---|---|---|---|
| Dry | ON | ON | OFF | ON |
| Moist | OFF | OFF | ON | OFF |

## Pin Connections

| Arduino Pin | Component |
|---|---|
| A0 | Sensor Module AO |
| D13 | Pump Driver |
| D12 | Red LED |
| D11 | Green LED |
| D10 | Buzzer |

## Repository Files

- `Arduino Code.txt` – Arduino program.
- `Connection_Map.txt` – Pin connections and circuit details.
- `Guide.txt` – Project guide and working procedure.
- `Image_1.jpeg` – Hardware setup.
- `TinkerCad.png` – Circuit design.

## Software Used

- Arduino IDE
- Tinkercad

## Project Details

**Platform:** Arduino UNO  
**Project Type:** IoT / Automation  
**Controller:** Arduino UNO

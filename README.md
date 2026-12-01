# IoT-Based Wind Turbine Monitoring & Fault Prediction System

Real-time condition monitoring and predictive maintenance system for wind turbines using ESP32, multi-sensor telemetry, and Machine Learning.

## Hardware & Sensors Used
* **Microcontroller:** ESP32
* **Vibration:** MPU6050 (Accelerometer & Gyroscope)
* **Temperature & Humidity:** DHT11
* **Current Sensing:** ACS712
* **Rotational Speed (RPM):** Hall Effect Sensor

## Software & ML Stack
* **Firmware:** Embedded C / Arduino IDE
* **Cloud & Dashboard:** IoT Cloud Telemetry Dashboard
* **Fault Prediction:** Python, Scikit-Learn (Random Forest Classifier)

## How It Works
1. Sensors continuously capture vibration, current, temperature, and rotor speed data on the ESP32.
2. Telemetry data is streamed to the cloud dashboard for live visualization.
3. A trained Random Forest ML model classifies operating states and flags early mechanical/electrical anomalies.

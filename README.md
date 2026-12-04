# Real-Time Motion Monitoring with KiwisIoT

A real-time motion monitoring system using a **PIR sensor**, **ESP8266 NodeMCU**, and **KiwisIoT**. The ESP8266 reads the PIR sensor's digital output and sends the motion status to a KiwisIoT dashboard over Wi-Fi.

> **Motion detected:** `True`  
> **No motion detected:** `False`

## Project Highlights

- ESP8266-based motion detection
- PIR sensor digital input
- Real-time motion monitoring
- Wi-Fi communication
- KiwisIoT dashboard integration
- True / False motion status
- Serial Monitor output

## Components Required

| Component | Quantity |
|---|---:|
| ESP8266 NodeMCU | 1 |
| PIR Sensor Module | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |
| Computer / Laptop | 1 |

## Circuit Connections

| PIR Sensor | ESP8266 NodeMCU |
|---|---|
| VCC | 3.3V |
| GND | GND |
| OUT | D7 |

## circuit diagram
<img width="573" height="445" alt="image" src="https://github.com/user-attachments/assets/0aa9c26d-40c1-4c8b-b197-1c56e83aea99" />

## Technologies Used

ESP8266 NodeMCU · PIR Sensor · Arduino C++ · Arduino IDE · KiwisIoT · Wi-Fi

The PIR sensor's OUT pin is connected to D7, configured as a digital input.
## Project Demonstration

### Hardware Setup
![ESP8266 and PIR sensor hardware setup](images/hardware-setup.jpg)


### Arduino IDE Code
![Arduino IDE project code](images/arduino-code.png)

## Software Requirements

- Arduino IDE
- ESP8266 board package
- KiwisIoT Arduino library
- KiwisIoT account
- Wi-Fi connection

## How It Works

1. The PIR sensor detects changes in infrared radiation caused by movement.
2. The ESP8266 reads the sensor output on pin D7.
3. `HIGH` is interpreted as motion detected (`True`).
4. `LOW` is interpreted as no motion (`False`).
5. The ESP8266 sends the status to KiwisIoT Channel 0.
6. A Label widget on the dashboard displays the received status.

### Project Workflow

```text
PIR Sensor
    ↓
ESP8266 NodeMCU (D7)
    ↓
Digital Reading
    ↓
Motion Detection Logic
    ↓
True / False
    ↓
Wi-Fi
    ↓
KiwisIoT Channel 0
    ↓
Dashboard Label Widget
```

## KiwisIoT Dashboard Configuration

| Setting | Value |
|---|---|
| Widget | Label |
| Widget Name | Motion Detection |
| Channel ID | 0 |
| Possible Values | True / False |

The Channel ID in the dashboard must match the channel used in the Arduino code.

### KiwisIoT Dashboard
![KiwisIoT dashboard showing motion status](images/dashboard.png)

## Complete Arduino Code

Before uploading, replace the Wi-Fi and Topic ID placeholders with your own values. Do not commit real credentials to a public repository.

```cpp
#include <ESP8266WiFi.h>
#include <KiwisIoT.h>

const char* ssid = "YOUR_WIFI_NAME";
const char* pass = "YOUR_WIFI_PASSWORD";

const char* topic = "YOUR_DASHBOARD_TOPIC_ID";

#define PIR_PIN D7

KiwisIoT kiwisiot(ssid, pass, topic);

void sendMotionStatus() {

  int pirState = digitalRead(PIR_PIN);

  String motionStatus;

  if (pirState == HIGH) {
    motionStatus = "True";
  }
  else {
    motionStatus = "False";
  }

  Serial.println();
  Serial.println("---------- PIR MONITORING ----------");

  Serial.print("PIR Sensor Value: ");
  Serial.println(pirState);

  Serial.print("Motion Status: ");
  Serial.println(motionStatus);

  if (pirState == HIGH) {
    Serial.println("Motion: DETECTED");
  }
  else {
    Serial.println("Motion: NOT DETECTED");
  }

  kiwisiot.send("0", motionStatus);

  Serial.print("Sent to KiwisIoT Channel 0: ");
  Serial.println(motionStatus);
}

void setup() {

  Serial.begin(115200);
  Serial.println("     PIR MOTION MONITORING    ");

  pinMode(PIR_PIN, INPUT);

  Serial.println("PIR sensor initialized");

  Serial.println("Connecting to KiwisIoT...");

  kiwisiot.begin();

  Serial.println("KiwisIoT initialized");
  Serial.println("Starting motion monitoring...");
}

void loop() {

  kiwisiot.run();

  static unsigned long lastSend = 0;

  if (millis() - lastSend >= 2000) {

    lastSend = millis();

    sendMotionStatus();
  }

  delay(100);
}
```

## Upload Instructions

1. Connect the ESP8266 NodeMCU to your computer.
2. Open Arduino IDE.
3. Install the ESP8266 board package and KiwisIoT Arduino library.
4. Select the correct ESP8266 board and COM port.
5. Enter your Wi-Fi name, password, and KiwisIoT Topic ID in the code.
6. Verify and upload the program.
7. Open Serial Monitor and select **115200 baud**.

## Expected Serial Monitor Output


### When Motion Is Detected

```text
---------- PIR MONITORING ----------
PIR Sensor Value: 1
Motion Status: True
Motion: DETECTED
Sent to KiwisIoT Channel 0: True
```

### When No Motion Is Detected

```text
---------- PIR MONITORING ----------
PIR Sensor Value: 0
Motion Status: False
Motion: NOT DETECTED
Sent to KiwisIoT Channel 0: False
```

The program sends the motion status approximately every two seconds.

### Serial Monitor Output
![Serial Monitor showing motion detected](images/serial-monitor.png)

## Testing

**Motion detected**
1. Move in front of the PIR sensor.
2. The sensor should output `HIGH`.
3. The Serial Monitor and dashboard should show `True`.

**No motion detected**
1. Move away from the sensor's detection area.
2. The sensor should output `LOW`.
3. The Serial Monitor and dashboard should show `False`.

PIR modules may need a short stabilization period after power-up. Behavior can vary with the sensor module, its settings, and the environment.

## Troubleshooting

**PIR sensor does not detect motion**
- Check VCC, GND, and OUT wiring.
- Confirm OUT is connected to D7.
- Check sensor orientation and detection range.
- Allow the sensor to stabilize after powering on.

**Dashboard does not receive data**
- Check Wi-Fi credentials and internet connection.
- Verify the KiwisIoT Topic ID.
- Confirm the dashboard widget uses Channel ID `0`.
- Check that the KiwisIoT library is installed.

**Motion status seems incorrect**
- Check the PIR sensor's digital output.
- Confirm the D7 connection.
- Verify that HIGH / LOW matches your sensor's behavior.

## Applications

- Room occupancy monitoring
- Entry monitoring
- Motion monitoring systems
- Smart lighting concepts
- Security monitoring concepts
- Smart home automation

## KiwisIOT github link
https://github.com/Kiwistron/KiwisIoT-Projects/tree/main/esp8266/005-pir-kiwisiot

## Future Improvements

- LED or buzzer alerts
- Motion detection counter
- Relay-based automation
- Mobile notifications
- Additional IoT sensors

## Summary

This project demonstrates a PIR motion monitoring system using ESP8266 NodeMCU and KiwisIoT. The PIR sensor detects movement, the ESP8266 processes the digital signal, and the motion status is sent over Wi-Fi to a KiwisIoT dashboard, where it is displayed as `True` or `False`.

---



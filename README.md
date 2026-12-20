# ESP32 GitHub OTA – Blink

A simple ESP32 LED Blink application used to test and demonstrate **GitHub-based Over-The-Air (OTA) firmware updates**.

This project provides a basic firmware image that can be deployed to an ESP32 remotely, allowing firmware updates without physically connecting the board to a computer every time.

## Features

- LED blinking using the ESP32.
- Wireless firmware update support through GitHub OTA.
- Simple firmware for testing OTA deployment.
- Arduino framework-based implementation.
- No need for a USB connection during supported OTA updates.

## Hardware Requirements

- ESP32 Development Board
- USB cable (for initial firmware flashing)
- Wi-Fi network
- LED (onboard LED or external LED, depending on board configuration)

## Software Requirements

- Arduino IDE
- ESP32 Arduino Core
- GitHub repository for hosting firmware binaries
- ESP32 OTA update implementation

## Working Principle

1. The ESP32 runs the Blink firmware.
2. A compiled firmware binary is made available through GitHub.
3. The OTA update mechanism checks for and downloads the new firmware.
4. The ESP32 installs the firmware wirelessly.
5. After restarting, the updated firmware runs on the board.

## Blink Code

```cpp
void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
    digitalWrite(LED_BUILTIN, HIGH);
    delay(1000);

    digitalWrite(LED_BUILTIN, LOW);
    delay(1000);
}
```

## OTA Firmware Deployment

The compiled `.bin` firmware file can be hosted in this GitHub repository and made available to the ESP32 OTA update mechanism.

**Note:** This Blink sketch is the test firmware. The OTA update functionality is handled by the separate OTA implementation running on the ESP32.

## Project Objective

To establish and test a GitHub-based firmware distribution workflow for ESP32 devices, making remote firmware updates easier and reducing the need for repeated physical USB programming.

## Future Improvements

- Automatic firmware version checking.
- Release-based firmware distribution.
- OTA update progress monitoring.
- Firmware integrity verification.
- Update failure recovery and rollback support.

## Author

**Hariharan B**

GitHub: [hariharan07-uv](https://github.com/hariharan07-uv)

---

*Learning and experimenting with ESP32 firmware development and wireless OTA deployment.*


# System Architecture

## 1. Top-Level Architecture

Paper Shoot is an open-source digital camera based on the ESP32-S3-WROOM-1U-N8R8 microcontroller and the OV2640 image sensor.

The custom-designed PCB integrates the main processing unit, camera interface, power management circuitry, USB connectivity, and removable storage interface.

The system is organized into the following functional blocks:

- Main processing unit: ESP32-S3.
- Image acquisition: OV2640 camera sensor.
- Storage interface: microSD card connector.
- Power management: DC-DC converter and voltage regulators.
- User interface: Physical buttons and status LED.
- External connectivity: USB-C connector.

<img width="1220" height="500" alt="image" src="https://github.com/user-attachments/assets/56d83942-888e-4f78-9b30-9ba52319c8db" />

## 2. Connection Diagram

The ESP32-S3 communicates with the OV2640 image sensor through an 8-bit parallel Digital Video Port (DVP) interface. The camera also uses an SCCB interface for sensor configuration and dedicated synchronization signals for image acquisition.

The main camera signals include:

- CAM_SDA: Camera configuration data.
- CAM_SCL: Camera configuration clock.
- CAM_XCLK: External clock supplied to the camera.
- CAM_PCLK: Pixel clock.
- CAM_VSYNC: Vertical synchronization.
- CAM_HREF: Horizontal reference signal.
- CAM_D0–CAM_D7: Eight-bit image data bus.
- CAM_RESET: Camera reset control.
- CAM_PWDN: Camera power-down control.

The microSD card communicates with the ESP32-S3 through the SDMMC interface configured in 1-bit mode, using the following signals:

- SD_CLK: Clock signal.
- SD_CMD: Command signal.
- SD_DAT0: Data signal.

Additional GPIO connections are assigned to the physical shutter button, mode selection button, and status LED.

The USB-C connector provides the board's USB connectivity and power input, according to the hardware design.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/8636436c-bc4b-46a3-9074-145ebd4d1126" />

## 3. Power Supply Architecture

The PCB supports two power input sources:

- USB-C power input (USB_5V).
- External battery input (BAT+).

The power management circuit includes a TPS63001 DC-DC converter and additional voltage regulators.

The schematic identifies the following power rails:

| Power Rail | Purpose |
|---|---|
| USB_5V | USB power input |
| BAT+ | Battery input |
| SYS_IN | System power input |
| 3V3 | Main 3.3 V supply |
| CAM_2V8 | Camera supply |
| CAM_1V3 | Camera supply |

<img width="1774" height="500" alt="image" src="https://github.com/user-attachments/assets/ed4d77cb-7cc7-4c6f-9107-77a1c84c7d96" />

## 4. Peripherals

The main peripheral interfaces identified in the design are:

| Peripheral | Function |
|---|---|
| OV2640 | Digital image acquisition |
| microSD interface | Removable storage |
| USB-C | Power and USB connectivity |
| Physical buttons | User interaction |
| Status LED | Operating status indication |

## 5. Main Interfaces and Couplings

The system integrates several electrical and communication interfaces.

| Interface | Components | Purpose |
|---|---|---|
| Camera control | ESP32-S3 / OV2640 | Sensor configuration |
| Parallel camera bus | ESP32-S3 / OV2640 | Image data acquisition |
| microSD interface | ESP32-S3 / microSD | Data storage |
| USB | USB-C / ESP32-S3 | Connectivity and programming |
| GPIO | ESP32-S3 / buttons and LED | User interaction |


## 6. Final Hardware Development

The final hardware implementation is based on the ESP32-S3-WROOM-1U-N8R8 microcontroller and the OV2640 camera module, integrated into a custom-designed PCB.

Unlike the initial proof of concept, which relied on a computer webcam and a Python application, the final design is intended to perform image acquisition directly through the OV2640 sensor.

The PCB design includes the camera interface, power management circuitry, USB-C connectivity, microSD storage interface, and physical user controls.

Five assembled PCBs have been ordered from JLCPCB. Hardware integration and validation will take place once the manufactured boards are received.

## 7. Firmware (FW)

The firmware is developed using Arduino IDE for the ESP32-S3 microcontroller.

### 7.1 Initial Proof of Concept

The initial prototype used an ESP32 connected to a computer-based camera application developed in Python.

The prototype demonstrated basic user interaction and serial communication between the microcontroller and the computer.

Its main functions included:

- Physical shutter button detection.
- Button debouncing.
- Serial command communication.
- Status LED control.
- Capture status and error indications.

Image acquisition in this prototype was handled by the computer webcam and Python application.

### 7.2 Dedicated Camera Firmware

A dedicated firmware has been developed for the final ESP32-S3 and OV2640 hardware architecture.

The firmware is organized into separate modules to improve code structure, readability, and maintenance.

Its main software modules are:

- Digital_Camera.ino: Main application and system coordination.
- pins_config.h: Hardware pin assignments and configuration parameters.
- camera_module.cpp / camera_module.h: Camera initialization and JPEG image capture.
- storage.cpp / storage.h: microSD initialization and image file storage.
- controls.cpp / controls.h: Physical button handling and status LED control.

The implemented firmware includes the following functions:

- OV2640 camera initialization.
- JPEG image capture at UXGA resolution (1600 × 1200).
- Image storage on a microSD card.
- Physical shutter button control.
- Capture mode selection.
- Five-second self-timer mode.
- LED status indication during system operation and image capture.

The firmware has successfully compiled in Arduino IDE. Hardware integration and functional validation are pending until the assembled PCBs are received.
## 8. Main Functions

The main intended functions of Paper Shoot are:

- Digital image capture.
- Camera sensor control.
- Image data acquisition.
- Removable storage through microSD.
- User interaction through physical controls.
- USB connectivity.

These functions will be validated after hardware assembly and firmware integration.

## 9. Main Connectors

| Reference | Connector | Function |
|---|---|---|
| J1 | 24-pin FPC connector | Camera interface |
| J2 | microSD card connector | Removable storage |
| J3 | USB-C connector | USB connectivity and power |
| J4 | 2-position connector | Battery input |

## 10. Development Status

The electronic design has been completed, and five assembled PCBs have been ordered from JLCPCB.

The dedicated firmware for the ESP32-S3 and OV2640 has been developed and successfully compiled in Arduino IDE.

The project is currently awaiting hardware integration and validation.

The next development activities include:

- Receiving and inspecting the manufactured PCBs.
- Verifying the power supply and voltage regulation stages.
- Integrating and testing the OV2640 camera module.
- Testing microSD initialization and image storage.
- Validating the shutter button, mode selection button, and status LED.
- Performing image capture and system-level functional tests.
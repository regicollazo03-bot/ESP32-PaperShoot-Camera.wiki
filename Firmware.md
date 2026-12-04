<html>

[Firmware/Digital_Camera](https://github.com/regicollazo03-bot/ESP32-PaperShoot-Camera/tree/main/Firmware/Digital_Camera)

<body>
<!--StartFragment--><h1><span>Digital Camera Firmware</span></h1><p><span>This directory contains the firmware developed for the Paper Shoot digital camera project, based on the ESP32-S3 microcontroller and the OV2640 camera module.</span></p><h2><span>Main Features</span></h2><ul><li><p><span>Image capture using the OV2640 camera.</span></p></li><li><p><span>JPEG image format with UXGA resolution (1600 × 1200).</span></p></li><li><p><span>Image storage on a microSD card using the SDMMC interface.</span></p></li><li><p><span>Physical shutter button.</span></p></li><li><p><span>Capture mode selection.</span></p></li><li><p><span>Five-second self-timer mode.</span></p></li><li><p><span>LED status indicator.</span></p></li></ul><h2><span>Project Structure</span></h2>
File | Description
-- | --
Digital_Camera.ino | Main application
pins_config.h | GPIO and hardware configuration
camera_module.h/.cpp | Camera initialization and image capture
storage.h/.cpp | microSD initialization and image storage
controls.h/.cpp | Button and LED management

<h2><span>Hardware</span></h2><ul><li><p><span>ESP32-S3-WROOM-1U-N8R8</span></p></li><li><p><span>OV2640 camera module</span></p></li><li><p><span>microSD card</span></p></li><li><p><span>SW2 shutter button</span></p></li><li><p><span>SW3 mode selection button</span></p></li><li><p><span>D3 status LED</span></p></li></ul><h2><span>Development Environment</span></h2><ul><li><p><span>Arduino IDE</span></p></li><li><p><span>ESP32 board package by Espressif Systems</span></p></li><li><p><span>ESP32-S3 Dev Module</span></p></li><li><p><span>PSRAM enabled</span></p></li></ul><h2><span>Development Status</span></h2><p><span>Firmware compilation completed successfully. Hardware validation and functional testing will be performed once the PCB is manufactured and assembled.</span></p><!--EndFragment-->
</body>
</html>
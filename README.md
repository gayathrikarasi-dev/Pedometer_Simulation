# smart-pedometer-freertos

A real-time smart pedometer project developed using STM32, MPU6050 sensor, and FreeRTOS.

This project detects human steps by reading accelerometer and gyroscope data from the MPU6050 sensor and processes it using threshold-based logic.

## Features
- Real-time step counting
- MPU6050 accelerometer + gyroscope integration
- FreeRTOS task scheduling
- UART serial output
- LED indication on step detection
- Threshold and swing-based step detection

## Hardware Used
- STM32F429 Discovery Board
- MPU6050 Sensor
- UART Serial Monitor
- On-board LEDs

## Software Used
- STM32CubeIDE
- Embedded C
- HAL Drivers
- FreeRTOS

## Working
The sensor data is continuously read using I2C.

The project calculates acceleration magnitude and gyroscope swing.

A step is detected when:
- acceleration crosses threshold
- swing is detected
- previous value was below threshold

Once detected:
- step count increments
- value is sent through queue
- LED toggles
- count is printed on UART

## Output
Example:
Step count = 1
Step count = 2
Step count = 3

## Future Improvements
- Distance calculation
- Calories burned estimation
- OLED display
- Bluetooth mobile app integration
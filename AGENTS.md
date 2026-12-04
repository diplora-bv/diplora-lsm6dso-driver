# Diplora LSM6DSO driver

This repository contains the nRF Connect SDK v3.4.1 code for a device driver `west` module allowing a MCU to interface with a LSM6DSO IMU chip.

The module provides:
- an interface contract `lsm_imu.h` specifying a *read and decode* API to stream timestamped IMU data over to the firmware app
- a devicetree binding of per-device initialization properties
- implementation samples under the `samples/` directory

# Design requirements

## Initialization
The driver is responsible for powering up the IMU, establishing communication over I2C and configuring it using the values specified in the devicetree node.

## Communication
The drive is responsible for providing the firmware with an easy 
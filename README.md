## ST ULD Drivers for VL53 Devices

This folder includes the ULD drivers for ST's VL53L5, VL53L7 and VL53L8 devices 

The files are copied and modified to prefix global functions with "VL53_" and fixing typos to unify the APIs for the drivers.

To update the drivers, downlowd `STSW-IMG023.zip` and `STSW-IMG043_ULD.zip` from STs product page for VL53L5 and VL53L7/Vl53L8 devices.
Then call `python update.py` to automatically unpack.
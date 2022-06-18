The StarPointer printed circuit board uses both surface-mounted and through-hole type components. To minimize soldering difficulties, we recommended soldering all the SMD components first.

The most suggested soldering order lists in below:

1. Solder the STM32F103C8 microcontroller.
2. Solder the USBLCLC6-2SC6 and RT9193-33GB ICs, respectively.
3. Solder all SMD resistors and capacitors.
4. Solder the status LED - _D1_
5. Solder 8.000MHz and 32.768kHz crystals. Solder the 32.768kHz crystal to the ground plane for a more stable connection.
6. Solder CR1220 battery holder.
7. Solder all the male and female header blocks such as _J1_, _J2_, _M1_, and _M2_. 
8. Solder USB-B micro connector.
9. Plug ADXL345 and HM5883L modules to _M1_ and _M2_ sockets.
10. Insert a 3V CR1220 type Lithium battery into the battery holder.
11. Connect ST-Link/V2 programmer to the PCB and [flash the microcontroller](Firmware#flash-firmware).

All the above soldering steps are clearly shown in the [video available here](https://youtu.be/OOE7l4sul2Y).
Welcome to the Arduino-GPS-GSM wiki!

## A cheap portable GPS tracker with GSM/GPRS.

### Components

- Arduino nano clone board (10 pieces for € 12,26 from [AliExpress](https://fr.aliexpress.com/item/10PCS-Pro-Mini-Atmega168-Module-5V-16M-FOR-Arduino-Nano-Replace-Atmega328-NEW/32619878248.html))
- A SIM800C (€ 5,37 from [AliExpress](https://fr.aliexpress.com/item/SIM800C-GSM-GPRS-module-STM32-microcontroller-51-equipped-with-Bluetooth-and-high-TTS/32706527912.html)) or SIM800L (€ 3,63 from [AliExpress](https://fr.aliexpress.com/item/Free-shipping-1PCS-LOT-Smallest-SIM800L-GPRS-GSM-Module-MicroSIM-Card-Core-BOard-Quad-band-TTL/32537804483.html)) chip for GSM/GPRS
- A NEO6MV2 (€ 7,11 from [AliExpress](https://fr.aliexpress.com/item/Free-Shipping-1PC-Ublox-NEO6MV2-GPS-Module-Aircraft-Flight-Controller-For-Arduino-New/1765520677.html)) chip for GPS 
- Enclosure will most likely be 3D printed
- Powered from a rechargeable battery

### Functional needs

- Polling frequency should be remotely managed (by texting the module)
- Report to gmaps
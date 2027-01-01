# esp32-drone
custom esp32 drone is a light weight drone powered by an esp32 microcontroller. 
p.s to the reviewer the uh arm like holes will hold the propellers that i will make as a cad project later

# features
the Pcb board works as the body of the drone, mitigating the need to design a separate 3d printed body. it has a battery which can be charged using a usbc cable.

# zine
<img width="585" height="729" alt="Screenshot 2026-12-29 135453" src="https://github.com/user-attachments/assets/c96aeb19-c382-41e5-bf77-d9790a65a192" />

# schematic
<img width="853" height="645" alt="image" src="https://github.com/user-attachments/assets/17ee4c42-4219-41be-98c3-79aa268deb27" />

# pcb

<img width="570" height="631" alt="image" src="https://github.com/user-attachments/assets/7e26febd-2627-4a31-b567-c398ef6da620" />

# 3d view
<img width="722" height="631" alt="image" src="https://github.com/user-attachments/assets/dda3e77b-bfdd-43ad-8a98-2349de119ee2" />

# firmware 
First, download the ESP32 Flash Download Tool
Extract it to a folder and double-click on the .exe file to run it. When prompted, select ESP32 in the chip type field and click on OK.
Select the firmware file with the ESPDrone.bin file and add the address as 0x00. Select the proper COM port and click on erase. Once the flash erase is complete, click on START to flash the firmware
# BOM
| Reference | Qty | Value / Part | Package / Footprint | Supplier | Unit Cost (USD) | Line Total (USD) | Notes |
| :--- | :---: | :--- | :--- | :--- | :---: | :---: | :--- |
| C1, C4 | 2 | 10uF MLCC | `Capacitor_SMD:C_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=10uF%200603%20MLCC) | $0.0150 | $0.0300 | Est. 0603 MLCC unit price |
| C2 | 1 | 470pF MLCC | `Capacitor_SMD:C_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=470pF%200603%20MLCC) | $0.0050 | $0.0050 | Est. 0603 MLCC unit price |
| C3 | 1 | 2.2uF MLCC | `Capacitor_SMD:C_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=2.2uF%200603%20MLCC) | $0.0100 | $0.0100 | Est. 0603 MLCC unit price |
| C5 | 1 | 10uF MLCC | `Capacitor_SMD:C_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=10uF%200603%20MLCC) | $0.0150 | $0.0150 | Est. 0603 MLCC unit price |
| C6, C11, C12 | 3 | 10uF MLCC | `Capacitor_SMD:C_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=10uF%200603%20MLCC) | $0.0150 | $0.0450 | Est. 0603 MLCC unit price |
| C7, C8, C9, C14 | 4 | 0.1uF (100nF) MLCC | `Capacitor_SMD:C_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=100nF%200603%20MLCC) | $0.0050 | $0.0200 | Est. 0603 MLCC unit price |
| C10, C13, C15, C16, C17, C18 | 6 | 1uF MLCC | `Capacitor_SMD:C_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=1uF%200603%20MLCC) | $0.0080 | $0.0480 | Est. 0603 MLCC unit price |
| D1 | 1 | SS34 Schottky Diode | `Diode_SMD:D_SMA` | [LCSC](https://www.lcsc.com/search?q=SS34%20SMA) | $0.0300 | $0.0300 | Est. unit price |
| D2, D3, D4, D5, D6, D7 | 6 | LED (0603) | `LED_SMD:LED_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=LED%200603) | $0.0100 | $0.0600 | Est. 0603 LED unit price |
| D8, D9, D10, D11 | 4 | 1N4148W Diode | `Diode_SMD:D_SOD-323` | [LCSC (C466653)](https://www.lcsc.com/product-detail/C466653.html) | $0.0050 | $0.0200 | Verified listing |
| J1 | 1 | USB_C_Receptacle_USB2.0_14P | `Connector_USB:USB_C_Receptacle_14P` | [LCSC](https://www.lcsc.com/search?q=TYPE-C%2014P) | $0.1500 | $0.1500 | Est. 14P/16P receptacle |
| J2 | 1 | Conn_01x02 Male Header | `PinHeader_1x02_P2.00mm_Vertical` | [LCSC](https://www.lcsc.com/search?q=Pin%20Header%202.00mm%201x2) | $0.0500 | $0.0500 | Est. 2.00mm header |
| J3, J4 | 2 | Conn_01x06_Socket | `PinHeader_1x06_P2.54mm_Vertical` | [LCSC](https://www.lcsc.com/search?q=Female%20Header%202.54mm%201x6) | $0.0800 | $0.1600 | Est. 2.54mm female socket |
| J7, J8, J9, J10 | 4 | Conn_01x02_Socket | `PinHeader_1x02_P1.27mm_Horizontal` | [LCSC](https://www.lcsc.com/search?q=Female%20Header%201.27mm%201x2) | $0.0600 | $0.2400 | Est. 1.27mm horizontal socket |
| Q1 | 1 | AO3401A (P-MOSFET) | `Package_TO_SOT_SMD:SOT-23` | [LCSC](https://www.lcsc.com/search?q=AO3401A) | $0.0400 | $0.0400 | Est. SOT-23 P-MOSFET |
| Q2, Q3, Q4, Q5 | 4 | AO3400A (N-MOSFET) | `Package_TO_SOT_SMD:SOT-23` | [LCSC (C20917)](https://www.lcsc.com/product-detail/MOSFETs_Alpha-Omega-Semicon-AO3400A_C20917.html) | $0.0426 | $0.1704 | Verified listing |
| Q6 | 1 | DDC114TU-7-F | `SOT-363_SC-70-6` | [LCSC (C526523)](https://lcsc.com/product-detail/Transistors-NPN-PNP-Diodes-Incorporated-DDC114TU-7-F_C526523.html) | $0.1200 | $0.1200 | Est. unit cost |
| R1, R3 | 2 | R (0603 Resistor - TBD) | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=0603%20resistor) | $0.0020 | $0.0040 | Specify resistance value |
| R2 | 1 | 470R Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=470R%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R4 | 1 | 100k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=100k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R5, R6, R8, R9, R13, R17, R18, R19, R20 | 9 | 10k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=10k%200603) | $0.0020 | $0.0180 | Est. 0603 resistor |
| R7 | 1 | 4.7k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=4.7k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R10 | 1 | 81k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=81k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R11 | 1 | 91k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=91k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R12 | 1 | 2.1k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=2.1k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R14 | 1 | 47.5k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=47.5k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R15, R16, R21 | 3 | 1k Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=1k%200603) | $0.0020 | $0.0060 | Est. 0603 resistor |
| R22 | 1 | 31.3K Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=31.3k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R23 | 1 | 41.3K Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=41.3k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| R24 | 1 | 100K Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=100k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| Rprog1 | 1 | 3.3K Resistor | `Resistor_SMD:R_0603_1608Metric` | [LCSC](https://www.lcsc.com/search?q=3.3k%200603) | $0.0020 | $0.0020 | Est. 0603 resistor |
| SW2 | 1 | K3-1280S-F2 Slide Switch | `SW-SMD_9x3-5mm` | [LCSC (C92658)](https://lcsc.com/product-detail/Toggle-Switches_9mm-3-5mm_C92658.html) | $0.0500 | $0.0500 | Est. unit cost |
| U1 | 1 | MIC5219-3.3YM5 (3.3V LDO) | `Package_TO_SOT_SMD:SOT-23-5` | [LCSC (C29613)](https://www.lcsc.com/product-detail/Low-Dropout-Regulators-LDO_MICROCHIP_MIC5219-3-3YM5_MIC5219-3-3YM5_C29613.html) | $0.3521 | $0.3521 | Verified listing |
| U2 | 1 | ESP32-WROOM-32 | `RF_Module:ESP32-WROOM-32` | [LCSC (C82899)](https://www.lcsc.com/product-detail/C82899.html) | $4.5018 | $4.5018 | Verified 1+ price (N8/E variant ~$3.26) |
| U3 | 1 | TP4056-42-ESOP8 | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` | [LCSC (C16581)](https://www.lcsc.com/product-detail/C16581.html) | $0.0873 | $0.0873 | Verified listing |
| U4 | 1 | MPU-6050 | `InvenSense_QFN-24_4x4mm_P0.5mm` | [LCSC (C24112)](https://www.lcsc.com/product-detail/C24112.html) | $17.3528 | $17.3528 | Verified TDK InvenSense listing |
| U5 | 1 | CP2102N-A02-GQFN28 | `QFN-28-1EP_5x5mm_P0.5mm` | [LCSC (C1550553)](https://www.lcsc.com/product-detail/C1550553.html) | $1.5894 | $1.5894 | Verified 1+ price |
| **TOTAL** | **74** | **Total Estimated Cost** | — | — | — | **$25.20** 

# credits
circuit digest on youtube (i used their guide to make the schematic and pcb board shape and used their firmware)
i think this was a good start before making my very own custom drone without any guide as i got to learn alots about drones work :)!

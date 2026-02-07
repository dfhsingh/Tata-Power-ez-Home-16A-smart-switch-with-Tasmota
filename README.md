## Tata Power ez Home 16A Smart Switch (Tasmota)

This repository provides instructions and configuration for flashing **Tasmota** firmware onto the **Tata Power ez Home 16A Smart Switch**.

<img width="489" height="416" alt="image" src="https://github.com/user-attachments/assets/49484a3b-3899-406c-bcdd-64793aaaa61b" />


---

### Hardware Preparation

To flash the device, you need to open the casing to access the PCB. You will find a row of 5 pin holes used for serial communication.

> [!TIP]
> The pin holes are extremely small. A helpful trick is to use individual strands from a **LAN (Ethernet) cable** to bridge the connection to your breadboard or FTDI programmer.

<img width="1440" height="1918" alt="image" src="https://github.com/user-attachments/assets/2c63eeaa-2578-44b7-a5d3-7049481f1035" />


#### Pinout & Wiring

Connect your FTDI programmer (set to **3.3V**) to the corresponding pins on the board.

| FTDI Pin | Switch Pin |
| --- | --- |
| VCC | 3.3V |
| GND | GND |
| TX | RX |
| RX | TX |
| GPIO0 | GND (Hold during boot to enter Flash Mode) |

---

### Installation & Configuration

1. **Flash Firmware:** Use the [Tasmota Web Installer](https://tasmota.github.io/install/) or `esptool.py` to flash the latest `tasmota.bin`.
2. **Apply Template:** Once flashed and connected to Wi-Fi, navigate to **Configuration -> Configure Template** and paste the following:

```json
{"NAME":"Tata ezHome","GPIO":[0,0,0,2688,289,0,0,0,32,320,224,0,0,0],"FLAG":0,"BASE":18}

```

---

### Power Calibration

Since this is a 16A power monitoring switch, you **must calibrate** the voltage and current sensors to ensure accurate readings. You will need a multimeter or a known load (e.g., a 60W bulb).

Follow the [Tasmota Power Monitoring Calibration guide](https://tasmota.github.io/docs/Power-Monitoring-Calibration/) using these console commands:

* `VoltageSet <voltage>`
* `CurrentSet <milliamps>`
* `PowerSet <watts>`


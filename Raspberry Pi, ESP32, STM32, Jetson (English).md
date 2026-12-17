# **Raspberry Pi, ESP32, STM32 and NVIDIA Jetson** 

Functionality and comparison of four popular embedded platforms 

## **1. What each one is** 

### **Raspberry Pi** 

#### _Single-board computer_ 

A small, low-cost single-board computer. It runs a full Linux operating system (Raspberry Pi OS), has USB, HDMI, Ethernet and Wi-Fi, and behaves like a tiny desktop PC. It is not hard real-time, since Linux can delay a task by a few milliseconds. (Raspberry Pi also makes a separate microcontroller line, the Pico.) 

**Best for:** Servers, media centers, home automation hubs, robotics "brains", learning to code. 



<!-- Start of picture text -->
40-pin GPIO header<br>PCle connector<br>Gigabit Ethernet<br>SoC: CPU + GPU<br>RAM (LPDDR4X)<br>microSD slot<br>(underside) USB 3.0 ×2<br>Wi-Fi / Bluetooth<br>module<br>USB 2.0 ×2<br>RP1 I/O chip<br>USB-C power input display ×2MIPI camera /<br>Micro-HDMI ×2<br><!-- End of picture text -->

#### **Important pins** 

The 40-pin GPIO header is the main connector for wiring sensors and other electronics. Its signals use 3.3 V logic, so connecting a 5 V signal directly to a GPIO pin can damage the Raspberry Pi. 

**Power pins.** Pins 1 and 17 give 3.3 V for low-current sensors. Pins 2 and 4 give 5 V taken from the USB-C supply, for 5 V modules. Pins 6, 9, 14, 20, 25, 30, 34 and 39 are ground, and every external circuit must share that ground. 

**I²C bus (pins 3 and 5).** GPIO2 (SDA) and GPIO3 (SCL) carry I²C data and clock, used by sensors such as temperature, motion and small displays. The board includes pull-up resistors on these lines. 

**UART serial (pins 8 and 10).** GPIO14 (TXD) transmits and GPIO15 (RXD) receives, for GPS modules or another microcontroller. Connect TX of one device to RX of the other. 

**SPI bus (pins 19, 21, 23 and 24).** GPIO10 (MOSI), GPIO9 (MISO), GPIO11 (SCLK) and GPIO8 (CE0) form the SPI bus, used by displays, SD card readers and ADC chips. 

**Hardware PWM (pins 12, 32 and 33).** GPIO18 (pin 12), GPIO12 (pin 32) and GPIO13 (pin 33) can generate precise PWM signals for servos and smooth LED dimming. 

**Reserved ID pins (27 and 28).** GPIO0 and GPIO1 carry the EEPROM bus that identifies attached HATs. Leave them unconnected unless you use a HAT that needs them. 

Raspberry Pi, ESP32, STM32 and NVIDIA Jetson  |  Page 1 

### **ESP32** 

_Microcontroller with built-in Wi-Fi and Bluetooth_ 

A microcontroller from Espressif with Wi-Fi and Bluetooth built into the chip. It has no operating system in the PC sense: you run a single program (often on FreeRTOS) written in Arduino C++, ESP-IDF or MicroPython. It is very cheap and can sleep at microamp levels, so it can run on batteries for months. 

**Best for:** IoT, sensors, smart-home devices, wireless nodes, simple displays. 



<!-- Start of picture text -->
GPIO pins<br>Power / GND pins<br>口<br>EN (reset) button<br>Antenna (PCB trace) USB-UART bridge<br>USB port<br>3.3 V regulator<br>ESP32 module BOOT button<br>(CPU + Wi-Fi/BT)<br><!-- End of picture text -->

#### **Important pins** 

Pin names are printed on the board silkscreen and differ between ESP32 variants. Almost any GPIO can be assigned to I²C, SPI, UART or PWM in software. A few pins matter at boot, and all pins use 3.3 V logic. 

**3V3 and 5V (VIN).** 3V3 is the 3.3 V output of the on-board regulator, for sensors. Its current is limited, so check the board rating. 5V (VIN) takes 5 V from USB or an external supply and feeds the regulator; use it to power 5 V modules. 

**GND.** Ground. Every connected part must share it. 

**EN (reset).** Pulling this pin to ground resets the chip and turns off the 3.3 V regulator. The EN button does this for you. 

**BOOT (GPIO0).** Hold BOOT while pressing reset to enter flashing mode, which is needed to upload code. In normal use it is an ordinary pin. 

**UART0 console (GPIO43 TX, GPIO44 RX).** These are wired to the USB-UART bridge. Code uploads and serial monitor messages use them. Their function cannot be changed. 

**Analog inputs (GPIO1 to GPIO10).** These are ADC1 channels, for analog sensors such as potentiometers. The ADC2 channels (GPIO11 to GPIO20) cannot be used while Wi-Fi is on. 

**Strapping pins (GPIO3, GPIO45, GPIO46).** Read at boot to choose the boot mode and voltages. Avoid loads that could hold them at the wrong level during reset. 

**Flash and PSRAM (GPIO26 to GPIO32).** Used internally by the flash and PSRAM on most modules, so they are not available for general use. 

Raspberry Pi, ESP32, STM32 and NVIDIA Jetson  |  Page 2 

### **STM32** 

_ARM Cortex-M microcontroller family_ 

A huge family of ARM Cortex-M microcontrollers from STMicroelectronics, from tiny ultra-lowpower chips to 400+ MHz parts. Its strength is rich, precise peripherals (fast ADCs, motor-control timers, CAN, USB, DACs) and deterministic real-time behavior. Most models have no Wi-Fi (some have BLE or LoRa), and the tooling is more demanding. 

**Best for:** Motor control, drones, medical devices, automotive, power electronics, industrial equipment. 



<!-- Start of picture text -->
Morpho headers<br>Break-off line<br>Arduino headers<br>User button B1<br>LD2 user LED<br>USB connector<br>STM32 target MCU<br>ST-LINK debugger<br>Reset button B2 00000 Crystal oscillator<br>SWD header<br><!-- End of picture text -->

#### **Important pins** 

Nucleo boards bring the MCU pins out in three ways. The Morpho headers (CN7 and CN10) carry every pin of the chip. The Arduino headers (CN5 to CN9) use the Uno layout, so shields fit. Pin mapping depends on the exact model, so check the board user manual (UM1724 for Nucleo-64 boards). Most pins are 3.3 V, and only some are 5 V tolerant. 

**Arduino pins (D0 to D15, A0 to A5).** Digital and analog pins in the Uno layout. On Nucleo-64 boards, D0 and D1 are PA3 (RX) and PA2 (TX). These are the same USART2 lines that carry the USB serial port through the on-board ST-LINK debugger. 

**LD2 user LED (D13, PA5).** The green LED on the board, controlled from your code. Blinking it is the usual first test. On some models LD2 is on PB13 instead. 

**B1 user button (PC13).** Wired to PC13 on Nucleo-64 boards. Read it as a digital input in your code. 

**NRST and B2 (reset).** The reset line of the MCU. The B2 button pulls it low to restart the chip. 

**SWD debug header (SWDIO, SWCLK).** Used to program and debug the MCU. On these boards SWDIO is PA13 and SWCLK is PA14, and both are also on the Morpho header. 

**Power pins (3V3, 5V, VIN, GND, IOREF).** 3V3 and 5V are outputs, and GND is ground. VIN accepts external power. IOREF tells shields the I/O voltage. 

Raspberry Pi, ESP32, STM32 and NVIDIA Jetson  |  Page 3 

### **NVIDIA Jetson** 

_AI edge computer (CPU + GPU)_ 

A family of AI edge computers: an ARM CPU plus an NVIDIA GPU (CUDA and Tensor cores) on one module, running Linux with the JetPack SDK. It is built to run neural networks locally. It is the most powerful and the most expensive of the four, and it uses the most power. 

**Best for:** Computer vision, multi-camera analytics, autonomous robots, drones, generative AI at the edge. 



<!-- Start of picture text -->
40-pin GPIO header<br>Gigabit Ethernet<br>Orin module under USB-A ×4<br>heatsink and fan<br>microSD slot DisplayPort<br>(NVMe SSD)M.2 Key M slots USB-C<br>M.2 Key E slot<br>(Wi-Fi / Bluetooth) DC power jack<br>MIPI CSI camera<br>connectors ×2<br><!-- End of picture text -->

#### **Important pins** 

The 40-pin header on the Jetson Orin Nano developer kit has the same physical layout as the Raspberry Pi header, so many HATs and wiring diagrams carry over. Unlike the Pi, its pins are not fixed to one function. NVIDIA’s jetson-io tool assigns each pin to I²C, SPI, UART, I²S or PWM, so check the configuration before wiring anything. 

**Power pins.** Pins 1 and 17 give 3.3 V. Pins 2 and 4 give 5 V from the kit supply. Pins 6, 9, 14, 20, 25, 30, 34 and 39 are ground. Confirm the signal logic level in the carrier board specification before connecting any 5 V device. 

**Common signal functions.** In the Pi-style layout, pins 3 and 5 are usually I²C, pins 8 and 10 are usually UART, and pins 19, 21, 23 and 24 are usually SPI. Confirm this on your own configuration with jetson-io. 

**PWM (pin 13).** Pin 13 is PWM8. Once it is disabled, jetson-io cannot re-enable it, so avoid disabling it unless you are sure you do not need it. 

**ID EEPROM pins (27 and 28).** On Pi-style boards these identify attached HATs. Leave them alone unless you have checked their function in jetson-io. 

**DC power jack.** The main power input, not part of the 40-pin header. It is a 5.5 mm × 2.5 mm barrel jack, so use the adapter supplied with the kit. 

Raspberry Pi, ESP32, STM32 and NVIDIA Jetson  |  Page 4 

## **2. Comparison table** 

|**Characteristic**|**Raspberry Pi**|**ESP32**|**STM32**|**NVIDIA Jetson**|
|---|---|---|---|---|
|**Type**|Single-board computer|Microcontroller (MCU) with Wi-Fi/BT|Microcontroller (MCU) family|AI edge computer (CPU + GPU)|
|**Example models**|Pi 5|ESP32-S3|F4 / H7|Orin Nano / AGX Orin|
|**Processor**|Quad-core ARM Cortex-A76, ~2.4<br>GHz|Dual-core Xtensa (or RISC-V), up to<br>240 MHz|ARM Cortex-M0 to M7/M33, ~48-<br>550 MHz|6-12 core ARM Cortex-A78AE +<br>NVIDIA GPU|
|**RAM**|1-16 GB|~512 KB (+ up to 8 MB external<br>PSRAM)|~4 KB to ~1 MB|4-64 GB (shared CPU/GPU)|
|**Storage**|microSD / NVMe SSD|4-16 MB flash|16 KB-2 MB flash|microSD / NVMe SSD / eMMC|
|**Operating system**|Linux (full OS)|None / FreeRTOS|None / RTOS (FreeRTOS, Zephyr)|Linux (Ubuntu + JetPack)|
|**Real-time**<br>**determinism**|Low (not hard real-time)|Medium|Very high|Low|
|**Connectivity**|Wi-Fi, BT, Ethernet, USB, HDMI|Wi-Fi + Bluetooth built in|UART/SPI/I2C/CAN/USB; wireless<br>only on some models|Ethernet, USB, Wi-Fi (on some kits),<br>PCIe, MIPI cameras|
|**Peripherals / I/O**|40-pin GPIO (digital, limited analog)|GPIO, ADC, touch, PWM|Best-in-class: fast ADC/DAC,<br>advanced timers, CAN|GPIO header, plus many<br>camera/display interfaces|
|**AI capability**|Limited (CPU, or with an add-on<br>accelerator)|Light TinyML (keyword spotting,<br>simple sensors)|TinyML (some newer models have<br>an NPU)|Excellent: roughly 40 to 275+ TOPS<br>on Orin modules|
|**Power consumption**|~3-12 W|~0.1-0.8 W active, µA in deep sleep|mW to ~1 W|~7-60 W (more on the largest<br>modules)|
|**Approx. price**|~$45-120|~$3-15|Chip ~$1-20; dev boards ~$10-30|~$250 (Orin Nano) to ~$2,000+|
|**Programming**|Python, C/C++, anything on Linux|Arduino C++, ESP-IDF,<br>MicroPython|C/C++ (HAL, CubeIDE), Zephyr,<br>Rust|Python, C++, CUDA, TensorRT,<br>PyTorch|
|**Learning curve**|Easy|Easy-medium|Medium-hard|Medium-hard|
|**Typical uses**|Servers, hobby projects, education,<br>home automation|IoT, wireless sensors, smart devices|Motor control, drones, industrial,<br>medical|Computer vision, robotics, AI at the<br>edge|



_Prices and specs depend on the exact model, and newer versions keep appearing, so check the current datasheet before buying._ 

Raspberry Pi, ESP32, STM32 and NVIDIA Jetson  |  Page 5 

## **3. Which one to choose** 

- **A general-purpose mini computer** (a server, a UI, scripts, a camera hub): Raspberry Pi. 

- **A cheap, wireless, battery-friendly gadget** : ESP32. 

- **Precise timing, motor control or industrial reliability** : STM32. 

- **Heavy neural networks or video analytics on the device** : Jetson. 

These are often combined in one project. A common pattern is a Jetson or Raspberry Pi making high-level decisions (vision, planning) while an STM32 or ESP32 handles the real-time motor and sensor control and the wireless links. 

Raspberry Pi, ESP32, STM32 and NVIDIA Jetson  |  Page 6 


# **Microcontroller families for industrial robots** 

Functionality, important pins, advantages and disadvantages of eight platforms 

## **1. What each one is** 

An industrial robot rarely has a single microcontroller. The central controller (industrial PC or PLC) plans trajectories, while MCUs, DSPs and SoCs live in the servo drives, joint drivers, sensors and safety modules. This document summarizes the eight most common families for those roles. 

### **TI C2000** 

_Real-time microcontrollers for motor and power control (Texas Instruments)_ 

A family of 32-bit MCUs/DSPs (C28x core, and RISC-V or Arm in the newer series) designed specifically for digital motor control and power electronics. Common models: F28069 (entry level), F28379D (dual core, the reference for servos) and F2837x/F28P65x (high performance, with CLA and control accelerators). Its strength is the combination of high-resolution PWM, very fast ADCs and control loops with minimal latency. 

**Best for:** Servo drives, inverters, high-performance FOC, digital power supplies, robot joint drivers. 



<!-- Start of picture text -->
ADC inputs (ADCINx)<br>ePWM (GPIO0-11)<br>3V3 / GND (power)<br>eQEP / SCI / CAN<br>C2000 MCU<br>MCU C2000<br>Boot mode (GPIO84, 72)<br>JTAG (TCK, TMS, TDI, TDO)<br>Reset XRSn<br>USB / XDS110 debug 日O日<br>USB<br><!-- End of picture text -->

_Illustrated diagram of a TI C2000-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- 32-bit C28x core at 90-200 MHz with FPU and TMU (trigonometry); dual core + CLA on the F2837x 

- ePWM with ~150 ps resolution (HRPWM), hardware dead band and trip zones 

- 12- or 16-bit ADCs with sampling synchronized to the PWM (up to 3.5 MSPS on the F2837x) 

- eQEP for quadrature encoders, SDFM (sigma-delta) and CAN / CAN FD depending on the model 

- Mature libraries: MotorControl SDK, DigitalPower SDK and the Code Composer Studio environment 

Microcontroller families for industrial robots  |  Page 1 

##### **Advantages and disadvantages** 

##### **Advantages** 

- Very low latency and high determinism in current loops (10-100 kHz) 

- Very complete, well-documented control peripherals 

- ADC-to-PWM loop with no CPU intervention 

- Many examples of FOC, sensorless observers and power control 

##### **Disadvantages** 

- Proprietary architecture: steeper learning curve than ARM 

- Smaller community ecosystem than STM32 

- Few general-purpose peripherals (no strong USB or Ethernet on many models) 

- Less open tooling; flash code is often run from RAM 

#### **Important pins** 

Pins vary with the package. The LAUNCHXL-F28379D LaunchPad is used as a reference. Almost all pins are 3.3 V GPIOs and are not 5 V tolerant. Multiplexing is chosen in software. 

**Power and ground.** 3V3 supplies the logic and the analog reference inputs. VDDA/VSSA supply the ADC and must be filtered. Share GND with the power circuit, taking care not to route powerstage currents through the analog ground. 

**PWM outputs (ePWM1 to ePWM12).** GPIO0 to GPIO11 map to EPWM1A/B up to EPWM6A/B on most boards. They drive the inverter bridges. Each module generates a complementary pair with dead band. 

**Analog inputs (ADCINA0 to A5, B0 to B5, C and D).** They accept 0 to 3.3 V (internal or external reference). The current signal must be conditioned and an RC filter placed before the pin. They must not exceed VDDA. 

**Encoder (eQEP1/2/3: A, B, Index, Strobe).** For example GPIO20 and GPIO21 as EQEP1A and EQEP1B, and GPIO23 as index. They read incremental encoders; absolute ones (BiSS-C, EnDat) usually use SPI or the driver logic. 

**Communication (SCI, SPI, I²C, CAN).** SCIA on GPIO28 (RX) and GPIO29 (TX) usually goes to the USB serial port. CANA on GPIO30 (RX) and GPIO31 (TX) connects to an external CAN transceiver. 

**Protection trip (Trip Zone and X-BAR).** The TZ inputs or those of the Input X-BAR shut down the PWMs in hardware on overcurrent or fault. It is the most important safety pin in a motor design. 

**Debug and boot (TCK, TMS, TDI, TDO, XRSn, GPIO84 and GPIO72).** JTAG programs and debugs. XRSn is the external reset (active low). The boot-mode GPIOs, read at reset, choose between flash, SCI, CAN, etc. 

##### **Typical uses** 

- Servo drives for robot axes and cobots 

- Solar inverters, EV chargers and digital power supplies 

- Sensorless motor control (observers) and pumps 

- Positioners and CNC machines 

Microcontroller families for industrial robots  |  Page 2 

### **STM32** 

_ARM Cortex-M family from STMicroelectronics_ 

The most widespread family of ARM Cortex-M microcontrollers, with hundreds of models. For industrial robotics the G4 series stands out (Cortex-M4 at 170 MHz with motor timers and CORDIC and FMAC math accelerators), along with the F7/H7 (Cortex-M7 at 216 to 550 MHz, multimedia and Ethernet) and the newer H5 and N6 (with security and NPU). It has a huge ecosystem and is the best entry point to motor control. 

**Best for:** Joint drivers, collaborative robots, prototypes, axis controllers, gateways and sensors. 



<!-- Start of picture text -->
User button B1 (PC13)<br>User LED LD2 (PA5) Morpho: TIM1 PA8-10, PB13-15<br>USB (ST-LINK + USART2) USB ST-LINK STM32 Arduino: A0-A5, D0-D15<br>On-board ST-LINK MCU STM32<br>Reset NRST Power 3V3 / 5V / GND<br>SWD (PA13, PA14)<br><!-- End of picture text -->

_Illustrated diagram of a STM32-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- Cortex-M0+ to M7/M33 cores; from 48 MHz to about 550 MHz 

- Advanced timers (TIM1/TIM8) with complementary PWM, dead band and brake input (BKIN) 

- Fast 12- and 16-bit ADCs, comparators, op-amps and DACs integrated on the G4 

- FDCAN, USB, Ethernet and, depending on the model, FMC, QUADSPI and TrustZone 

- Free tools: STM32CubeIDE, CubeMX and the MCSDK library for FOC 

##### **Advantages and disadvantages** 

##### **Advantages** 

- Huge ecosystem and community: documentation, examples and forums 

- Excellent cost/performance ratio and wide availability 

- Low-cost Nucleo boards with an integrated ST-LINK debugger 

- Scalable: migrate from G4 to H7 keeping tools and peripherals 

##### **Disadvantages** 

- Higher ADC-to-PWM latency than a C2000 in very fast loops 

- Limited functional safety (SIL/ASIL): self-test libraries exist, but most parts have no lockstep 

- Errata and HAL/LL complexity can force you to read the reference manual 

- No integrated EtherCAT: needs an external chip (for example LAN9252) or a software stack 

Microcontroller families for industrial robots  |  Page 3 

#### **Important pins** 

Pin assignment depends on the exact model. The Nucleo-G474RE board is used as an example; always check your board's user manual. Pins are 3.3 V, and only those marked FT tolerate 5 V. 

**Power (3V3, 5V, VIN, GND, IOREF, VDDA).** 3V3 and 5V are outputs, VIN accepts external power and VDDA powers the ADC (with its ferrite filter). 

**Power PWM (TIM1).** PA8, PA9 and PA10 are TIM1_CH1, CH2 and CH3 (high side). The complementary CH1N, CH2N and CH3N are on PB13, PB14 and PB15 (depending on remapping, also PA7, PB0 and PB1). They drive a three-phase bridge. 

**Emergency brake (TIM1_BKIN).** PA6 or PB12 can be configured as BKIN. If it is triggered, the hardware shuts down the PWM without software intervention. 

**Analog inputs (PA0 to PA7, PB0 and PB1).** ADC1 and ADC2 channels for phase currents and bus voltage. Maximum 3.3 V. 

**Encoder (TIM2, TIM3 or TIM4 in encoder mode).** For example PA0 and PA1 (TIM2_CH1 and CH2) read a quadrature encoder with no CPU load. 

**USART2 (PA2 TX and PA3 RX).** Connected to the ST-LINK virtual serial port. They are also on D1 and D0 of the Arduino connector. 

**FDCAN1 (PA11 RX, PA12 TX).** Needs an external CAN transceiver. It is the usual communication between joints. 

**LD2 (PA5), B1 (PC13), NRST.** The green LED, the user button and the chip reset. 

**SWD debug (PA13 SWDIO, PA14 SWCLK) and BOOT0.** SWD programs and debugs. BOOT0 (PB8 or the nBOOT0 bit) forces boot from the system bootloader. 

##### **Typical uses** 

- Joint drivers for cobots and light arms 

- Controllers for grippers, auxiliary axes and stepper motors 

- CAN or RS-485 sensor nodes and gateways 

- Prototypes and training tools 

Microcontroller families for industrial robots  |  Page 4 

### **Infineon AURIX TC3xx** 

_Multicore microcontrollers with functional safety (Infineon)_ 

A multicore family based on the TriCore architecture, with lockstep cores, up to 6 cores and 300 MHz. It was born in automotive (ASIL-D) and is used in safety control and high-level motor control. It includes the GTM (Generic Timer Module) for complex PWM, a hardware security module (HSM) and continuous monitoring functions. 

**Best for:** Controllers with functional-safety requirements, safe multi-axis control, gateways and systems certified to SIL 3 or PL e. 



<!-- Start of picture text -->
Analog inputs ANx<br>CAN transceiver<br>MCU AURIX (lockstep)<br>AURIX TC3xx User LEDs<br>GTM outputs (PWM, TOUTx)<br>Reset PORST / ESR0<br>VEXT power 3.3/5 V<br>Ethernet<br>DAP port (debug)<br>CAN<br>HT3<br><!-- End of picture text -->

_Illustrated diagram of a Infineon AURIX TC3xx-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- Up to 6 TriCore cores at 300 MHz, with lockstep cores on the safety ones 

- ASIL-D (ISO 26262) and libraries oriented to IEC 61508 SIL 3 

- GTM with TOM/ATOM for very flexible PWM and capture, EVADC and EDSADC (sigmadelta) 

- MultiCAN+, CAN FD, Ethernet (including TSN on the newest series), FlexRay and QSPI 

- HSM for secure boot and cryptography 

##### **Advantages and disadvantages** 

##### **Advantages Disadvantages** 

- Functional safety built in (lockstep, ECC, monitors) 

- Multicore power to separate safety and application 

- Very flexible real-time peripherals (GTM) 

- Safety support: diagnostic reports and certified tools 

- High cost of chip, tools and licenses 

- Steep learning curve: TriCore architecture and GTM are complex 

- Limited open ecosystem compared to ARM 

- Overkill for a robot without safety requirements 

Microcontroller families for industrial robots  |  Page 5 

#### **Important pins** 

Pins are named by port (Pxx.y). The AURIX TC375 Lite Kit board is used as a reference. Logic works at 3.3 V or 5 V depending on the chosen supply domain (VEXT), so verify it before connecting anything. 

**Power (VEXT, VDDP3, VDDM, VAREF, VSS).** VEXT powers the I/O ports (3.3 V or 5 V depending on configuration). VDDM and VAREF power and reference the ADCs and must be kept free of noise. 

**GTM PWM outputs (TOUTx).** Almost any port pin can be a TOM or ATOM output of the GTM. They are chosen in the pin multiplexer (PINMAP), which allows complementary PWM with dead band. 

**Analog inputs (ANx).** EVADC channels for currents and voltages. For sigma-delta signals, the EDSADC inputs are used. 

**Debug (DAP0, DAP1, DAP2) and TRST.** The 2- or 3-wire DAP (Device Access Port) is the programming and debug interface, faster than JTAG. 

**PORST and ESR0/ESR1.** PORST is the power-on reset. ESR0 is the bidirectional external reset. ESR1 also acts as an NMI input. They are used in safety supervision. 

**Boot mode pins (HWCFG).** The HWCFG pins, read at reset, define the boot mode. 

**Communication (CAN, Ethernet RGMII/RMII, QSPI, ASCLIN).** Each module is assigned to a pin group in the PINMAP. 

##### **Typical uses** 

- Robot controllers with SIL 3 or PL e requirements 

- Machine safety systems (safe stop, speed monitoring) 

- Autonomous vehicles (AGV, AMR) and automotive 

- Secure gateways between control and field networks 

Microcontroller families for industrial robots  |  Page 6 

### **Infineon XMC4000** 

_ARM Cortex-M4 for industrial drives (Infineon)_ 

A Cortex-M4F family from 80 to 144 MHz, intended for drives and automation. Its motor peripherals (CCU8 and POSIF) are easy to use. The XMC4800 and XMC4300 models include an integrated EtherCAT slave node, which avoids an external chip. 

**Best for:** Mid-range servos and industrial drives, EtherCAT nodes and auxiliary axis controllers. 



<!-- Start of picture text -->
Reset PORST<br>CCU8: PWM outputs<br>POSIF: encoder and hall Debug SWD / JTAG<br>MCU XMC4800 + ECAT XMC4800 VADC: analog inputs<br>Ethernet PHY USB<br>Ethernet (EtherCAT port 1)<br>Ethernet (EtherCAT port 2)<br>ETH USB<br><!-- End of picture text -->

_Illustrated diagram of a Infineon XMC4000-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- Cortex-M4F at 80-144 MHz, up to 2 MB flash 

- CCU8 for three-phase PWM with dead band and POSIF for hall sensors and encoder 

- 12-bit VADC (several groups with synchronized sampling) 

- Ethernet MAC, USB, CAN and, on the XMC4800 and XMC4300, an EtherCAT slave node 

- DAVE environment (free) with motor libraries 

##### **Advantages and disadvantages** 

##### **Advantages** 

- EtherCAT integrated in some models, saving cost and space 

- Motor peripherals that are easy to configure 

- Moderate price and long supply life 

- EtherCAT stack available in the Infineon ecosystem 

##### **Disadvantages** 

- Smaller community than STM32 

- Less power than an H7 or a high-end C2000 

- The DAVE environment is less up to date than current tools 

- No certified functional safety out of the box 

#### **Important pins** 

The XMC4800 Relax Kit board (the EtherCAT model) is used as a reference. Pins are named Px.y and their function is chosen among several alternatives (ALT). The logic level is 3.3 V. 

**Power (VDDP, VDDC, VAREF, VSS).** VDDP powers the ports at 3.3 V. VDDC is the core, generated internally. VAREF is the VADC reference. 

**CCU8 PWM outputs (CCU8x.OUTxy).** Each CCU8 module offers four slices with complementary outputs. They are mapped to Px.y pins through the alternate-function table. 

Microcontroller families for industrial robots  |  Page 7 

**Encoder and hall sensors (POSIF).** POSIFx.IN0, IN1 and IN2 inputs for quadrature, hall and index. 

**Analog inputs (VADC.Gx.CHy).** ADC channels for currents and bus voltage. 

**EtherCAT (ECAT0, ports P0 and P1).** On the XMC4800 the TXD, RXD and LINK pins of two Ethernet ports connect to two external PHYs. 

**Debug and boot (SWDIO, SWCLK, TMS, TCK, PORST).** SWD or JTAG for debugging. PORST is the power-on reset. The boot mode is chosen with configuration pins that depend on the model. **CAN, USB and UART (USIC).** The USIC modules are configured as UART, SPI or I²C on any available channel. 

##### **Typical uses** 

- Servo drives with EtherCAT 

- Axis controllers for machines and conveyors 

- Mid-range BLDC and PMSM motor drives 

- Industrial field nodes 

Microcontroller families for industrial robots  |  Page 8 

### **Renesas RZ/T2** 

_Real-time microprocessors for multi-axis servo (Renesas)_ 

A series with real-time Arm Cortex-R52 cores, designed for industrial control and multi-axis servo. The RZ/T2M integrates a Cortex-R52 of up to 800 MHz; the RZ/T2H adds Cortex-A55 cores alongside the Cortex-R52. They include high-speed encoder interfaces, an EtherCAT slave controller and industrial Ethernet (PROFINET, EtherNet/IP) on the same chip. 

**Best for:** High-performance servo controllers, multi-axis robots and axes synchronized over EtherCAT. 



<!-- Start of picture text -->
DDR memory Ethernet / EtherCAT<br>ETH<br>Boot flash Ethernet PHY<br>JTAG / SWD RZ/T2 MCU Renesas RZ/T2<br>Encoder connector MD pins (boot mode)<br>Multi-voltage power RS-485 transceiver<br><!-- End of picture text -->

_Illustrated diagram of a Renesas RZ/T2-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- Cortex-R52 (up to 800 MHz) and, in the RZ/T2H, Cortex-A55 for Linux 

- Large SRAM and native ECC 

- Absolute encoder interfaces: EnDat 2.2, BiSS-C, HIPERFACE DSL, A-format and T-format 

- EtherCAT slave controller and multi-port Ethernet switch 

- GPT timers for three-phase PWM and 12-bit ADCs with simultaneous sampling 

##### **Advantages and disadvantages** 

##### **Advantages** 

- The whole servo in one chip: control, encoder and communications 

- Very high real-time performance with low jitter 

- Good integration of industrial buses and highresolution encoders 

- No ASIC or FPGA needed for the encoder interface 

##### **Disadvantages** 

- It is a microprocessor: BGA package, manylayer PCB and external memory 

- Price and design complexity higher than an MCU 

- Small ecosystem and community 

- Documentation and support aimed at large customers 

#### **Important pins** 

Since these are BGA packages, pins are identified by function rather than by position. These are the groups that matter most in a servo design. Check the hardware manual of the exact model. 

Microcontroller families for industrial robots  |  Page 9 

**Power (VDD, VDD18, VDD33, AVDD, VSS).** Several voltages (core, 1.8 V, 3.3 V) with a defined start-up order. The sequence in the manual must be respected. 

**External memory (OCTA/QSPI, DDR).** Pins of the boot memory (serial flash) and, on some models, of the RAM. 

**Encoder interface (EnDat, BiSS-C, HIPERFACE DSL).** Dedicated pins with external RS-485 transceivers for high-speed absolute encoders. 

**PWM outputs (GPT) and ADC inputs.** Complementary GPT outputs with dead band for the inverter, and ADC channels synchronized with the PWM to measure currents. **Industrial Ethernet (ETHSW, ESC).** MII/RMII/RGMII ports to external PHYs for EtherCAT, PROFINET or EtherNet/IP. 

**Debug (JTAG/SWD) and boot mode (MD).** JTAG for debugging. The MD pins, read at reset, define where to boot from. 

**Reset (RES#) and watchdog (WDT).** Chip reset and supervision signals. 

##### **Typical uses** 

- Multi-axis industrial servos and high-speed robots 

- Motion controllers synchronized over EtherCAT 

- Machine tools and precision manipulators 

- Encoder-to-bus: converting encoders to an industrial network 

Microcontroller families for industrial robots  |  Page 10 

### **NXP i.MX RT and S32K** 

_High-performance MCUs (i.MX RT) and rugged automotive MCUs (S32K)_ 

NXP offers two complementary lines. The i.MX RT parts (RT1060, RT1170) are Cortex-M7 MCUs from 600 MHz to 1 GHz, with near application-processor performance and no internal flash. The S32K parts (S32K1 with Cortex-M4F and S32K3 with Cortex-M7 up to 240 MHz, some with lockstep) are automotive MCUs with ISO 26262 safety and long supply life. 

**Best for:** i.MX RT: high-level controllers, vision and HMI. S32K: joint drivers and rugged sensors with safety. 



<!-- Start of picture text -->
ADC inputs (ADCx_INy)<br>FlexCAN (CAN FD)<br>FlexPWM: PWMxA/B<br>MCU i.MX RT / S32K<br>Encoder QDC (PHASEA/B) i.MX RT<br>Boot mode (switches)<br>External flash (FlexSPI)<br>Debug SWD<br>USB ■<br>Reset POR_B<br>FlexSPI<br>Ethernet<br>USB ETH<br><!-- End of picture text -->

- _Illustrated diagram of a NXP i.MX RT and S32K-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- i.MX RT1170: Cortex-M7 at 1 GHz + Cortex-M4 at 400 MHz, with Ethernet (including TSN) and graphics 

- S32K3: Cortex-M7 up to 240 MHz, lockstep, ASIL B/D and HSE for security 

- FlexPWM (eFlexPWM) and quadrature decoder (ENC/QDC) for motor and encoder 

- FlexCAN (CAN FD), 12-bit ADC with XBAR to synchronize events 

- MCUXpresso and the Motor Control Toolbox library 

##### **Advantages and disadvantages** 

##### **Advantages** 

- Very high performance per euro (i.MX RT) 

- S32K combines functional safety, robustness and long-term support 

- XBAR interconnect matrix: flexible synchronization between peripherals 

- Good safety support and tools 

##### **Disadvantages** 

- i.MX RT has no internal flash: it needs external QSPI memory and careful boot design 

- Less popular ecosystem than STM32 

- Voluminous documentation with a medium learning curve 

- Fewer dedicated motor peripherals than a C2000 

Microcontroller families for industrial robots  |  Page 11 

#### **Important pins** 

The MIMXRT1170-EVK and S32K344 EVB boards are used as references. Pins have wide multiplexing (IOMUX) and work at 1.8 or 3.3 V, so check the supply bank. 

**Power (VDD_SOC, NVCC_xxx, VDDA_ADC, GND).** Each I/O bank (NVCC) sets the logic level of its group, and must not be mixed with signals of another level. 

**PWM outputs (FlexPWM PWMxA/B/X).** Complementary pairs with dead band, with fault inputs (FAULT) that shut down the bridge in hardware. 

**Encoder (QDC PHASEA, PHASEB, INDEX, HOME).** Quadrature decoder inputs. 

**Analog inputs (ADCx_INy).** ADC channels that can be synchronized with the PWM through XBAR. 

**Communication (FlexCAN, ENET, LPUART, LPSPI).** FlexCAN for CAN FD. The Ethernet pins (RMII or RGMII) go to the PHY. 

**Debug (SWDIO, SWCLK) and boot (BOOT_MODE, ONOFF, POR_B).** SWD for debugging. On the i.MX RT, BOOT_MODE and the fuses choose the boot memory. POR_B is the power-on reset. 

**External memory (FlexSPI) on the i.MX RT.** The FLEXSPI pins connect the QSPI or octal flash the code runs from. 

##### **Typical uses** 

- Robot controllers with HMI or light vision (i.MX RT) 

- Joint drivers and nodes with safety (S32K) 

- Ethernet/CAN gateways and sensor hubs 

- Mobile robotics and AGVs 

Microcontroller families for industrial robots  |  Page 12 

### **Microchip dsPIC33** 

_Digital signal controllers for motor control (Microchip)_ 

A family of 16-bit digital signal controllers (DSC) that combines an MCU core with a DSP engine. The dsPIC33CK (up to 100 MIPS) and dsPIC33CH (dual core) series are the most used in motor control. They integrate op-amps, comparators and DACs, which reduces the bill of materials of a small driver. 

**Best for:** Small BLDC and PMSM motor drivers, integrated actuators, grippers and low-cost controllers. 



<!-- Start of picture text -->
MOSFET bridge<br>Three-phase output U, V, W<br>MOSFET bridge (PWMxH/L) ICSP: MCLR, PGC, PGD<br>Current shunts (op-amp) dsPIC33 Reset MCLR<br>MCU dsPIC33CK Potentiometer (AN input)<br>Hall sensors UART / CAN FD<br>Encoder (QEIA, QEIB, INDX)<br><!-- End of picture text -->

_Illustrated diagram of a Microchip dsPIC33-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- 16-bit core with DSP engine (up to 100 MIPS on the 33CK) 

- High-resolution PWM (down to ~250 ps) with dead band 

- Fast 12-bit ADCs, op-amps, comparators and protection DACs integrated 

- QEI for encoder, CAN FD, UART, SPI and I²C 

- Tools: MPLAB X, Motor Control Application Framework (MCAF) 

##### **Advantages and disadvantages** 

##### **Advantages** 

- Low price and high analog integration 

- Free motor tools with configuration wizards 

- Small, easy-to-solder packages 

- Available in industrial temperature range 

##### **Disadvantages** 

- Limited power compared to Cortex-M or C2000 

- 16-bit architecture less common today 

- Less memory and fewer advanced communications (no Ethernet) 

- Smaller community than ARM 

#### **Important pins** 

The dsPIC33CK Motor Control Starter Kit board is used as an example. Many pins are remappable (PPS), and pin data must be checked in the datasheet of the exact part. Logic is 3.3 V and some pins tolerate 5 V. 

Microcontroller families for industrial robots  |  Page 13 

**Power (VDD, VSS, AVDD, AVSS, VCAP).** AVDD and AVSS power the ADC. VCAP requires an external capacitor for the core's internal regulator. 

**PWM outputs (PWMxH and PWMxL).** Complementary output pairs (PWM1H and PWM1L, etc.) for the three inverter phases. They support dead band and fault mode. 

**Analog inputs (ANx) and internal op-amps (OAxOUT, OAxIN+, OAxIN-).** Phase current is measured with the integrated amplifier and the ADC, with no external components. 

**Encoder (QEIA, QEIB, INDX, HOME).** Inputs of the QEI module, assignable through PPS. 

**Fault and protection (FLT, comparator with DAC).** The comparator with internal DAC shuts down the PWM in hardware on overcurrent. 

**Programming (MCLR, PGC and PGD).** ICSP with a programmer such as the PICkit. MCLR is the reset and programming-entry pin. 

**Communication (UART, SPI, I²C, CAN FD).** Mapped through PPS to almost any remappable pin. 

##### **Typical uses** 

- Small actuators and joint drivers 

- Electric grippers and auxiliary axes 

- Fans, pumps and low-cost BLDC drivers 

- Controllers integrated in the motor itself 

Microcontroller families for industrial robots  |  Page 14 

### **FPGA and SoC (Xilinx Zynq, Intel/Altera)** 

_Programmable logic with integrated processors_ 

An FPGA implements custom digital circuits that run in parallel with exact timing. SoC FPGAs such as the AMD/Xilinx Zynq-7000 and Zynq UltraScale+ (or the Intel/Altera Cyclone V SoC and Agilex) combine an Arm processor (the PS) with programmable logic (the PL). It is the option with the highest deterministic performance for multi-axis control. 

**Best for:** Synchronized control of many axes, special encoder interfaces, current loops above 100 kHz and high-performance robots. 



<!-- Start of picture text -->
microSD<br>DDR memory<br>microSD slot<br>MIO pins (PS peripherals) DDR<br>PL pins (IO_Lxx, PMOD)<br>QSPI flash (boot) DDR Zynq SoC<br>SoC Zynq (PS + PL)<br>JTAG (TCK, TMS, TDI, TDO)<br>Ethernet<br>Boot mode (MIO2-8)<br>Reset PS_POR_B<br>Power VCCINT / VCCO<br>ETTH<br>USB<br><!-- End of picture text -->

_Illustrated diagram of a FPGA and SoC (Xilinx Zynq, Intel/Altera)-type board, showing the most important pins and connectors. It is not a photo or the exact layout of a specific board._ 

##### **Key features** 

- PS with Arm Cortex-A9, A53 or R5 running Linux or an RTOS, plus a PL with thousands of logic and DSP blocks 

- Current loops of a few microseconds with fixed latency 

- Any custom interface: encoders (BiSS-C, EnDat), sigma-delta, EtherCAT, TSN, LVDS 

- Unlimited axes by replicating the control module in the PL 

- Tools: Vivado, Vitis and HLS libraries, or Quartus on Intel 

##### **Advantages and disadvantages** 

##### **Advantages** 

- Maximum determinism and parallelism, with no interference between axes 

- Total flexibility in peripherals and interfaces 

- One chip for real-time control and high-level planning 

- Scalable to dozens of axes 

##### **Disadvantages** 

- Higher chip and development cost; expensive tools in some cases 

- Very steep learning curve (HDL, synthesis, timing) 

- Higher power consumption and more complex power supply and PCB 

- Debugging and verification are slower than in software 

Microcontroller families for industrial robots  |  Page 15 

#### **Important pins** 

FPGA pins are divided into I/O banks, each with its own voltage (VCCO) and logic standard, and there is no fixed function per pin. The Zynq-7000 series is used as a reference. Pay special attention to the bank before connecting any signal. 

**Power (VCCINT, VCCAUX, VCCO, VCCPINT, VCCPAUX).** The core, the auxiliaries and each I/O bank (VCCO at 3.3 V, 1.8 V or 1.5 V) have their own voltage and a mandatory power-up sequence. 

**PS pins (MIO0 to MIO53).** They connect the processor's fixed peripherals: QSPI, SD, UART, Ethernet, USB and CAN. They do not go through the programmable logic. 

**PL pins (IO_Lxx, differential pairs).** Any signal assignable by the designer (PWM, encoder, SPI, LVDS). They are set in the constraints file (XDC). The _P and _N pairs are used for LVDS. 

**Configuration (PROGRAM_B, INIT_B, DONE).** They control loading the bitstream into the PL. INIT_B and DONE indicate the status. 

**Boot mode (BOOT_MODE on MIO).** The resistors on the boot MIO pins (MIO2 to MIO8 on Zynq-7000) choose booting from QSPI, SD or JTAG. 

**Reset and debug (PS_POR_B, PS_SRST_B and JTAG: TCK, TMS, TDI, TDO).** Power-on reset and system reset. JTAG loads the bitstream and debugs the processor. 

**Transceivers and clock (MGT, CLK).** Some models include high-speed serial transceivers. The dedicated clock pins (GC) feed the global clocks. 

##### **Typical uses** 

- Synchronized control of robots with many axes 

- Servo controllers with custom-interface encoders 

- Machine vision and real-time sensor fusion 

- Industrial network gateways (EtherCAT master or TSN) 

Microcontroller families for industrial robots  |  Page 16 

## **2. Comparison table** 

|**Characteristic**|**TI C2000**|**STM32**|**AURIX**|**XMC4000**|**Renesas RZ/T2**|**NXP i.MX RT /**<br>**S32K**|**dsPIC33**|**FPGA / SoC**|
|---|---|---|---|---|---|---|---|---|
|**Manufacturer**|Texas<br>Instruments|STMicro-<br>electronics|Infineon|Infineon|Renesas|NXP|Microchip|AMD/Xilinx, Intel|
|**Core**|C28x (32-bit),<br>CLA|Arm Cortex-M0 to<br>M7/M33|TriCore, up to 6<br>cores|Cortex-M4F|Cortex-R52 (+<br>A55 in T2H)|Cortex-M7 / M4 /<br>M33|16-bit dsPIC +<br>DSP|Arm A9/A53/R5 +<br>FPGA logic|
|**Typical frequency**|90-200 MHz|48-550 MHz|up to 300 MHz|80-144 MHz|up to ~800 MHz|240 MHz<br>(S32K3), up to 1<br>GHz (RT)|up to 100 MIPS|PS: 667 MHz-1.5<br>GHz; PL custom|
|**Motor control**|Excellent (ePWM,<br>HRPWM)|Very good<br>(TIM1/TIM8)|Very good (GTM)|Good (CCU8)|Very good (GPT)|Good (FlexPWM)|Good (high-res<br>PWM)|Custom, the best|
|**Functional safety**|Partial (some<br>parts)|Limited|Very high (ASIL-<br>D, SIL 3)|Limited|Medium-high<br>(ECC)|High (S32K3:<br>ASIL B/D)|Medium (Class B)|Depends on<br>design|
|**EtherCAT**|With external help<br>(model-<br>dependent)|External chip|External chip|Integrated<br>(XMC4800/4300)|Integrated|External chip or<br>software stack|No|Own core in PL|
|**Difficulty**|Medium-high|Medium|High|Medium|High|Medium|Low-medium|Very high|
|**Relative cost**|Medium|Low-medium|High|Medium|High|Medium|Low|High|
|**Typical use**|Servo drive|Cobots,<br>prototyping|Safe control|Industrial drive|Multi-axis servo|Control + safety|Small driver|Custom multi-axis|



_Values are indicative and vary with the exact model and version. Check the current datasheet before choosing._ 

Microcontroller families for industrial robots  |  Page 17 

## **3. Which one to choose** 

- Learning or prototyping a motor driver: STM32G4 or a TI C2000 LaunchPad. 

- Own high-performance servo drive: TI C2000, or Renesas RZ/T2 if you need an absolute encoder and EtherCAT on the same chip. 

- Collaborative robot with safety requirements: Infineon AURIX, NXP S32K3, or two redundant MCUs with certified safety libraries. 

- Compact, low-cost joint driver: dsPIC33 or STM32G4. 

- Drive with EtherCAT and no extra chip: XMC4800 or Renesas RZ/T2. 

- Many synchronized axes or special interfaces: FPGA or a Zynq-type SoC. 

In practice they are combined. A common pattern is an application processor or industrial PC that plans trajectories, one MCU or SoC per joint closing the current, speed and position loops, and an independent safety MCU supervising the safe stop (STO and SS1). 

Microcontroller families for industrial robots  |  Page 18 


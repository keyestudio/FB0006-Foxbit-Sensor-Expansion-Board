# FB0006 Fox:bit Reverse-Insertion-Protected Terminal Sensor Expansion Board

## 1. Product Introduction

The FB0006 Fox:bit Reverse-Insertion-Protected Terminal Sensor Expansion Board is a dedicated expansion board for the FB0001 Foxbit mainboard. The Foxbit mainboard integrates a wide range of resources, including buttons, touch sensing, a six-axis motion sensor, a light sensor, a microphone, a buzzer, a 5×7 RGB LED matrix, and temperature/humidity sensing. However, its gold-finger pins cannot directly connect to external modules.

This expansion board connects to the mainboard through the gold-finger slot on the left and extends the mainboard GPIO pins into standardized, reverse-insertion-protected terminal interfaces. Each interface is designed to prevent incorrect insertion and is clearly labeled with the pin number, power, and ground connections. Users can wire modules quickly and safely by following the silkscreen labels, effectively preventing damage caused by reversed connections.

The onboard DC-DC buck converter supports an external DC 7–12 V power input through a power switch. It provides 5 V for the servo ports and 3.3 V for the sensor ports, solving the problem of high-current actuators such as servos competing for limited USB power from the mainboard. I2C, UART, and SPI interface groups are also provided for convenient connection of displays, serial devices, storage devices, and other peripherals.

When used with the FB0001 mainboard, the expansion board is suitable for STEAM education, robotics, IoT, and DIY maker projects.

![FB0006 Fox:bit expansion board interface and terminal layout](./media/figure-1.png)

*Figure 1: FB0006 Fox:bit expansion board interface and terminal layout*

## 2. Main Interfaces

| Category | Interface Description |
| --- | --- |
| General digital/analog ports | Multiple reverse-insertion-protected 3-pin terminals (including GPIO27, 2, 25, 15, 32, 12, 14, and 26), with signal + 3V3 + GND |
| I2C port | Multiple reverse-insertion-protected SCL / SDA / 3V3 / GND terminals (SCL = GPIO22, SDA = GPIO21; shared bus) |
| Servo ports | Two yellow headers (GPIO12 / GPIO14, VCC = 5 V) |
| Serial port | TX = GPIO17, RX = GPIO16 (ESP32 UART2) |
| SPI-related ports | Grouped terminals for CS = 5, SCK = 18, MISO = 19, MOSI = 23, and related signals |
| Power interface | VIN = 7–12 V with an OFF/ON switch; 5 V and 3.3 V outputs |

Note: All sensor terminals are reverse-insertion-protected. When the same GPIO appears on multiple interfaces, those interfaces carry the same signal and only one module may be connected at a time, except for the I2C bus.

## 3. Product Features

**Reverse-insertion-protected terminals:** 16 white, reverse-insertion-protected terminal interfaces are provided. Each port includes signal, power, and ground connections. Incorrect insertion is physically prevented, making wiring safer and more reliable.

**Dedicated 5 V servo ports:** Two yellow servo headers (GPIO12 / GPIO14, VCC = 5 V) are powered by the onboard DC-DC converter from the external 7–12 V input, preventing servos from competing with the mainboard for USB current.

**Grouped common bus interfaces:** I2C, UART2, and SPI-related interfaces are grouped together, making it easier to connect OLED displays, serial modules, and other peripherals.

**16 GPIO pins fully exposed:** GPIO 2, 5, 12, 14, 15, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, and 32 are available, supporting digital, analog (GPIO32 uses ADC1), PWM, and DAC functions.

**Multiple programming methods supported:** Through the mainboard, the system supports Arduino IDE, MicroPython, KidsBlock, and MicroBlocks, making it suitable for STEAM classrooms and maker projects.

## 4. Technical Specifications

| Item | Specification |
| --- | --- |
| Product name | FB0006 Fox:bit Reverse-Insertion-Protected Terminal Sensor Expansion Board |
| Product number | FB0006 |
| Compatible mainboard | FB0001 Foxbit STEM Education Development Board (ESP32-D0WDQ6, dual-core 240 MHz, 520 KB SRAM, 4 MB Flash) |
| Connection method | Gold-finger slot on the left side of the expansion board |
| Terminal type | Reverse-insertion-protected terminals (white sensor ports) |
| External power input | DC 7–12 V (VIN port with power switch) |
| Power outputs | 5 V (servo-port VCC) and 3.3 V (sensor-port 3V3) |
| Number of white interfaces | 16 total (8 × 3-pin, 6 × 4-pin, and 2 × 5-pin) |
| Exposed GPIO pins | 2, 5, 12, 14, 15, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, and 32 (16 pins total) |
| Bus interfaces | I2C (SCL = 22 / SDA = 21), UART2 (TX = 17 / RX = 16), and SPI-related signals (CS = 5 / SCK = 18 / MISO = 19 / MOSI = 23) |
| Programming methods | Arduino IDE, MicroPython, KidsBlock, and MicroBlocks (through the mainboard) |
| Board dimensions | 67 × 64 × 13 mm |
| Weight | 29.4 g |

## 5. Typical Applications

**Sensor introduction lessons:** Connect modules such as LEDs, buttons, potentiometers, and light sensors directly through the reverse-insertion-protected terminals for safe and convenient digital, analog, and PWM experiments.

**Display and interaction:** Connect an OLED display through the reverse-insertion-protected I2C terminals to display sensor data and create dashboards or menus.

![Distance measurement and temperature/humidity display experiment](./media/figure-2.png)

*Figure 2: Distance measurement and temperature/humidity display experiment*

**Servo-driven mechanisms:** Connect 9 g servos to the 5 V servo ports to build pan-and-tilt platforms, robotic-arm joints, automatic doors, grippers, and other mechanisms.

![Dual-servo synchronized control experiment](./media/figure-3.png)

*Figure 3: Dual-servo synchronized control experiment*

**Serial peripherals:** Connect GPS modules, serial sensors, or another controller board through the serial terminals for data acquisition and communication between two boards.

**Robotics platforms:** Combine the expansion board with the FB0001 mainboard’s onboard six-axis motion sensor, RGB LED matrix, buzzer, and other resources to build desktop robots or STEAM competition projects.

![Color recognition and RGB light display experiment](./media/figure-4.png)

*Figure 4: Color recognition and RGB light display experiment*

## 6. Usage Notes

The expansion board does not contain a microcontroller and must be plugged into an FB0001 mainboard. Power off the system before connecting or disconnecting the mainboard or modules.

All sensor terminals are reverse-insertion-protected. Insert connectors in the correct orientation and never force them into place.

VIN accepts DC 7–12 V only. Connect the positive and negative terminals according to the + / – markings on the board. Reversed polarity or excessive voltage may damage the board. Before the first power-up, use a multimeter to verify that the 3.3 V and 5 V outputs are normal.

Multiple interfaces assigned to the same GPIO carry the same signal, so only one module may be connected at a time, except on the I2C bus.

GPIO2, GPIO12, and GPIO15 are ESP32 strapping pins. If uploading fails or the system does not start normally after a module is connected, disconnect the module and try again.

For analog readings, GPIO32 (ADC1) is recommended. Some other pins use ADC2, which cannot be used for analog readings while Wi-Fi is enabled.

I2C and SPI share buses with onboard peripherals such as the six-axis sensor, temperature/humidity sensor, and SD card. Before adding a new device, make sure that its address or chip-select signal does not conflict with an existing device.

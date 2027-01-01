<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# EON Prova — parity with Tinkercad Circuits, Wokwi, KiCad and EasyEDA

The bar (plan madde 51a): **nothing Tinkercad Circuits or Wokwi can do in electronics that EON
Prova cannot.** Tinkercad's 3D design is outside it. A second bar, KiCad and EasyEDA (madde
51o), comes after it and has a part of its own below. This table is updated in the same pull
request as the work. It records facts only: no rival artwork, code or text is copied.

**Tinkercad and Wokwi checked 25 December 2026; KiCad and EasyEDA checked 26 December 2026.
EON Prova column as of 27 December 2026.**

- **Tinkercad Circuits:** public pages only, without signing in: the help center, the official
  blog and the public read-only viewer of published circuits. **The editable editor was not
  opened**, so its component panel, inspector settings and block list are incomplete here.
- **Wokwi:** its documentation repository, the editor on a public unsaved project, the
  `wokwi-cli` part registry and the public board list.

## Legend

Rivals: ✓ yes · partly (with the limit) · — no · **?** unconfirmed (not seen in a source;
it is not a "no"). "? (third party says …)" rests only on a page that is neither Autodesk's
nor Wokwi's.

EON Prova: ✓ on a main branch and tested (in the window unless the row says otherwise; nothing but the engine is published
yet) · partly (with the limit) · in progress · ⏳ is planned, with the version it is aimed at, not
promised by date; "later" has no version yet, and where Tinkercad or Wokwi has the capability
it must get one before the bar of madde 51a is met · ✗ will not be done, with the reason · — none: deliberately absent

## Boards and microcontrollers

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Arduino Uno R3 (ATmega328P) | ✓ | ✓ | partly: no ADC, SPI, I2C yet |
| GPIO, external and pin-change interrupts | ✓ I/O; ? interrupts | ✓ | ✓ known differences from the chip (design §4.3) |
| Hardware timers | ? | ✓ Timer0/1/2; clock attribute | ✓ known differences from the chip |
| PWM | ✓ | ✓ pins 3, 5, 6, 9, 10, 11 | ✓ fast PWM at 0 and 255 written to registers differs |
| ADC (analog read) | ✓ | ✓ | ⏳ v0.0.1 |
| UART (hardware serial) | ✓ | ✓ | ✓ |
| SoftwareSerial | partly: offered, not tested | ? (noted for ATtiny85) | ⏳ v0.0.1 |
| I2C | ✓ | partly: master only | ⏳ v0.0.1 |
| SPI | partly: no peripheral confirmed | partly: master only | ⏳ v0.0.1 |
| EEPROM | partly: persistence untested | ✓ 1 KB | partly: not kept between runs; known differences |
| Watchdog | ? | ✓ | partly: known differences from the chip |
| Sleep modes | ? | ? | ⏳ v0.0.1 |
| Analog comparator | ? | — | ⏳ later |
| USB device (HID and the like) | ? | ? | ⏳ later |
| Arduino Mega 2560 | ? | ✓ ATmega2560, 256 KB flash | ⏳ v0.0.1 |
| Mega peripherals: Timer0–5, 4 UARTs, 15 PWM | ? | partly: SPI/I2C master only; no input capture, comparator | ⏳ v0.0.1 |
| Arduino Nano | ? | ✓ A6, A7 input only | ⏳ v0.0.1 |
| Arduino Leonardo | ? | ? | ⏳ later |
| ATtiny85 | ✓ "ATtiny" (the 85: third party says) | ✓ 8 KB flash | ⏳ v0.0.1 |
| ATtiny85 peripherals | ? (third party describes PWM limits) | partly: no Timer1, comparator, hardware UART | ⏳ v0.0.1 |
| Franzininho DIY (ATtiny85) | ? | ✓ | ⏳ v0.0.1 |
| BBC micro:bit (LEDs, buttons, compass, accelerometer, light) | ✓ pins 0, 1, 2, 3V, GND; no v2 parts at launch | ? | ⏳ v0.0.4 |
| micro:bit breakout | ✓ pins unconfirmed | ? | ⏳ v0.0.4 |
| micro:bit radio | ✓ between two boards | ? | ⏳ v0.0.4 |
| Raspberry Pi Pico (RP2040) | ? | ✓ 264 KB RAM; UF2 | ⏳ v0.0.4 |
| RP2040 peripherals | ? | partly: I2C/SPI master only; USB CDC only | ⏳ v0.0.4 |
| RP2040 PIO | ? | ✓ | ⏳ v0.0.4 |
| Second core (RP2040, RP2350) | ? | — | ⏳ v0.0.4 |
| Raspberry Pi Pico W | ? | ✓ (no docs page) | ⏳ v0.0.4 |
| Raspberry Pi Pico 2 (RP2350) | ? | partly: one Cortex-M33 core; no RISC-V cores | ⏳ v0.0.4 |
| RP2350 peripherals (DMA, 12 PWM slices, SHA-256) | ? | partly: PIO lacks new instructions | ⏳ v0.0.4 |
| Raspberry Pi Pico 2 W | ? | partly: WiFi, no Bluetooth | ⏳ v0.0.4 |
| Arduino Nano RP2040 Connect | ? | ? drawing only, no board type | ⏳ v0.0.4 |
| ESP32 (any) | ? (third party says —) | ✓ | ⏳ v0.0.5 |
| ESP32 DevKitC V4 | ? | ✓ | ⏳ v0.0.5 |
| ESP32 DevKit V1 | ? | ✓ community | ⏳ v0.0.5 |
| ESP32-S2-DevKitM-1 | ? | ✓ | ⏳ v0.0.5 |
| Franzininho WiFi (ESP32-S2) | ? | ✓ | ⏳ v0.0.5 |
| Wemos S2 mini | ? | ✓ | ⏳ v0.0.5 |
| ESP32-S3-DevKitC-1 | ? | ✓ | ⏳ v0.0.5 |
| ESP32-C3-DevKitM-1 | ? | ✓ | ⏳ v0.0.5 |
| Rust Board ESP32-C3 (with IMU and SHTC3) | ? | ✓ | ⏳ v0.0.5 |
| ESP32-C5-DevKitC-1 | ? | partly: beta | ⏳ v0.0.5 |
| ESP32-C6-DevKitC-1 | ? | ✓ | ⏳ v0.0.5 |
| ESP32-C61-DevKitC-1 | ? | ✓ | ⏳ v0.0.5 |
| ESP32-H2-DevKitM-1 | ? | ✓ | ⏳ v0.0.5 |
| ESP32-P4 preview | ? | partly: beta | ⏳ v0.0.5 |
| ESP32-P4 Function EV | ? | ? in registry only | ⏳ v0.0.5 |
| ESP32-S31-Function-CoreBoard-1 | ? | partly: beta | ⏳ v0.0.5 |
| ESP-Mosaico | ? | partly: display and touch; audio, buttons not | ⏳ v0.0.5 |
| XIAO ESP32-C3 | ? | ✓ | ⏳ v0.0.5 |
| XIAO ESP32-C6 | ? | ✓ | ⏳ v0.0.5 |
| XIAO ESP32-S3 | ? | ✓ | ⏳ v0.0.5 |
| ESP32-CAM | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| ESP32-2432S028R (CYD) | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| ESP32-S3-BOX | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| ESP32-S3-BOX-3 | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| M5Stack CoreS3 | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| Wemos LOLIN32 Lite | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| MCH2022 badge | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| Deneyap Kart v2 | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| Arduino Nano ESP32 | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| AITEWINROBOT ESP32-C3 SuperMini | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| AITEWINROBOT ESP32-H2 SuperMini | ? | ✓ onboard parts undocumented | ⏳ v0.0.5 |
| TinyPICO (ESP32) | ? | ? in registry only | ⏳ v0.0.5 |
| ESP32 core peripherals (GPIO, UART, SPI, RMT, LEDC, DMA, timers, watchdog, RNG, ADC) | ? | ✓ | ⏳ v0.0.5 |
| ESP32 I2C | ? | partly: master only, no 10-bit | ⏳ v0.0.5 |
| ESP32 PSRAM and flash sizes | ? | ✓ PSRAM 2–8 MB, flash 2–32 MB | ⏳ v0.0.5 |
| ESP32 USB serial | ? | partly: CDC, Serial/JTAG; no JTAG | ⏳ v0.0.5 |
| ESP32 I2S | ? | partly: original ESP32 in progress; not on S3, C3, C5, C6, P4 | ⏳ v0.0.5 |
| ESP32 TWAI (CAN) | ? | partly | ⏳ v0.0.5 |
| ESP32 RTC | ? | partly: pull-up/down only | ⏳ v0.0.5 |
| ESP32 MCPWM | ? | — | ⏳ v0.0.5 |
| ESP32 pulse counter (PCNT) | ? | ✓ | ⏳ v0.0.5 |
| ESP32 crypto accelerators | ? | ✓ | ⏳ v0.0.5 |
| ESP32 stack guard | ? | ✓ RISC-V only | ⏳ v0.0.5 |
| ESP32 ULP coprocessor | ? | partly: C6 only | ⏳ v0.0.5 |
| ESP32 Hall sensor | ? | — | ⏳ v0.0.5 |
| WiFi | — ESP8266 module no longer supported | ✓ to TCP/UDP; no ICMP | ⏳ v0.0.5 |
| Custom WiFi access points | ? | ✓ paid plans | ⏳ v0.0.5 |
| ESP-NOW between two boards | ? | ✓ VS Code only | ⏳ v0.0.5 |
| Bluetooth / BLE | ? | — | ⏳ later |
| STM32 Nucleo-64 C031C6 | ? | ✓ | ⏳ v0.0.6 |
| C031 peripherals | ? | partly: no DMA, IWDG, PWR, RTC | ⏳ v0.0.6 |
| STM32 Nucleo-32 L031K6 | ? | ✓ | ⏳ v0.0.6 |
| L031 peripherals | ? | partly: no comparator, DMA, LPUART, RTC | ⏳ v0.0.6 |
| STM32 Blue Pill (F103C8) | ? | ✓ | ⏳ v0.0.6 |
| Blue Pill peripherals | ? | partly: ADC1 basic; no ADC2, DMA, RTC | ⏳ v0.0.6 |
| STM32 Black Pill (F411CE) | ? | ? definition only | ⏳ v0.0.6 |
| STM32 Nucleo-L432KC | ? | ? definition only | ⏳ v0.0.6 |
| Several boards in one circuit | ✓ seen 3 Uno; code per board | partly: web and CLI run one; VS Code runs two ESP32 | partly: Unos joined by wires; the command line joins two by serial |

## Components — power and passive

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| 9 V battery | ✓ | — | ⏳ v0.0.2 |
| 1.5 V battery pack | ✓ 2–4 cells, AA/AAA, switch | — | ⏳ v0.0.2 |
| 3 V coin cell | ✓ | — | ⏳ v0.0.2 |
| Solar cell | ✓ adjustable light | ? | ⏳ v0.0.2 |
| Lemon battery | ✓ | ? | ⏳ v0.0.2 |
| Potato battery | ✓ | ? | ⏳ v0.0.2 |
| USB A plug (supply lead) | ✓ | ? | ⏳ v0.0.2 |
| LM7805 5 V regulator | ✓ | — | ⏳ v0.0.2 |
| LD1117V33 3.3 V regulator | ✓ | — | ⏳ v0.0.2 |
| Resistor | ✓ free value; bands redraw | partly: pull-up/down only | ✓ free value; bands redraw |
| Potentiometer | ✓ value; turned while running | partly: value 0–1023 | ⏳ v0.0.1 |
| Slide potentiometer | ? | partly: travel 15–100 mm | ⏳ v0.0.1 |
| Ceramic capacitor | ✓ value | — | ⏳ v0.0.2 |
| Electrolytic capacitor | ✓ value and voltage rating | — | ⏳ v0.0.2 |
| Inductor | ✓ units unconfirmed | — | ⏳ v0.0.2 |
| Transformer | ? | — | ⏳ v0.0.2 |
| Diode | ✓ | — | ⏳ v0.0.2 |
| Zener diode | ✓ breakdown setting unconfirmed | — | ⏳ v0.0.2 |
| Fuse | ? | — | ⏳ v0.0.2 |
| Bare thermistor | ? | — | ⏳ v0.0.1 |
| VCC symbol | ? | ✓ voltage attribute effect unconfirmed | ⏳ v0.0.1 |
| GND symbol | ? | ✓ | ⏳ v0.0.1 |
| Board supply pins (5V, 3V3, VIN) | ✓ power headers | ✓ no current or drop model | partly: voltage and current, no supply limit |

## Components — output

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| LED | ✓ 6 colours; 20 mA maximum | ✓ colour, label, brightness averaging | ✓ colours, current, average brightness |
| RGB LED | ✓ (third party says common cathode) | ✓ common anode or cathode | ⏳ v0.0.1 |
| LED bar graph (10) | ? | ✓ | ⏳ v0.0.1 |
| Light bulb (automotive) | ✓ | ? | ⏳ v0.0.2 |
| NeoPixel single | ✓ | ✓ chainable | ⏳ v0.0.1 |
| NeoPixel strip | ✓ lengths 4–20 | ✓ pixel count attribute | ⏳ v0.0.1 |
| NeoPixel Jewel | ✓ | ? | ⏳ v0.0.1 |
| NeoPixel Ring 12 | ✓ | ✓ pixel count attribute | ⏳ v0.0.1 |
| NeoPixel Ring 24 | ✓ | ✓ pixel count attribute | ⏳ v0.0.1 |
| NeoPixel matrix | ? | ✓ rows, columns, serpentine | ⏳ v0.0.1 |
| NeoPixel canvas / legacy matrix | ? | ? undocumented | ⏳ v0.0.1 |
| neopixel-serial LED type | ? | ? undocumented | ⏳ v0.0.1 |
| Splendida LED type | ? | ? undocumented | ⏳ v0.0.1 |
| APA102 matrix | ? | ? undocumented | ⏳ v0.0.1 |
| HUB75 matrix | ? | ? undocumented | ⏳ v0.0.1 |
| MAX7219 8×8 matrix | ? | ✓ chainable | ⏳ v0.0.1 |
| 7-segment display, 1 digit | ✓ anode type shown | ✓ anode or cathode | ⏳ v0.0.1 |
| 7-segment display, 2–4 digits | ? | ✓ with colon | ⏳ v0.0.1 |
| 4-digit 7-segment clock display (I2C) | ✓ | ? | ⏳ v0.0.1 |
| TM1637 4-digit display | ? | ✓ | ⏳ v0.0.1 |
| LCD 16×2, parallel | ✓ | ✓ 4/8-bit; no contrast pin | ⏳ v0.0.1 |
| LCD 16×2, I2C | ✓ PCF8574 or MCP23008 | ✓ PCF8574T, 0x27 | ⏳ v0.0.1 |
| LCD 20×4, parallel and I2C | ? | ✓ | ⏳ v0.0.1 |
| SSD1306 OLED 128×64 | ? | ✓ I2C only | ⏳ v0.0.1 |
| SSD1306, legacy part | ? | ✓ deprecated, I2C only | ⏳ v0.0.1 |
| SH1107 OLED 128×128 | ? | partly: no SPI | ⏳ v0.0.1 |
| ILI9341 TFT 240×320 | ? | partly: no reset or backlight pin | ⏳ v0.0.1 |
| ILI9341 with capacitive touch | ? | ✓ FT6206 | ⏳ v0.0.1 |
| Nokia 5110 (PCD8544) | ? | ✓ | ⏳ v0.0.1 |
| E-paper 2.9 in | ? | partly: beta community chip | ⏳ v0.0.1 |
| IL9163 128×128 colour LCD | ? | ? undocumented | ⏳ v0.0.1 |
| ST7789 1.54 in | ? | ✓ community chip | ⏳ v0.0.1 |
| ILI9881C 8 in MIPI DSI | ? | ? no docs | ⏳ v0.0.1 |
| PAL TV (black and white) | ? | partly: not in Add menu | ⏳ v0.0.1 |
| Piezo buzzer | ✓ output only | ✓ smooth/accurate, volume | ⏳ v0.0.1 |
| Micro servo (positional) | ✓ | ✓ 0–180°; no torque or current | ⏳ v0.0.1 |
| Continuous rotation servo | ? | ? | ⏳ v0.0.1 |
| DC motor | ✓ RPM readout | — | ⏳ v0.0.2 |
| DC motor with encoder | ✓ channels unconfirmed | — | ⏳ v0.0.2 |
| Hobby gearmotor | ✓ live RPM | — | ⏳ v0.0.2 |
| Vibration motor | ✓ | ? | ⏳ v0.0.2 |
| Bipolar stepper motor | ? library only, no part listed | partly: half-step shown; no coil current | ⏳ v0.0.1 |
| Biaxial stepper | ? | ✓ | ⏳ v0.0.1 |
| A4988 stepper driver | ? | partly: VMOT unused | ⏳ v0.0.1 |
| Relay SPDT (bare, with coil) | ✓ coil settings unconfirmed | ? | ⏳ v0.0.2 |
| Relay DPDT | ✓ | ✓ KS2E-M-DC5 | ⏳ v0.0.2 |
| Relay module | ? | ✓ NPN or PNP drive | ⏳ v0.0.2 |

## Components — input and sensors

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Pushbutton 12 mm | ✓ | ✓ key binding, latch | ✓ no bounce, no key binding |
| Pushbutton 6 mm | ? | ✓ | ✓ no bounce, no key binding |
| Slide switch | ✓ | ✓ SPDT | ⏳ v0.0.1 |
| DIP switch DPST | ✓ | ? | ⏳ v0.0.1 |
| DIP switch SPST ×4 | ✓ | ? | ⏳ v0.0.1 |
| DIP switch SPST ×6 | ✓ | ? | ⏳ v0.0.1 |
| DIP switch ×8 | ? | ✓ | ⏳ v0.0.1 |
| Membrane keypad | ✓ 4×4 | ✓ 3 or 4 columns, labels | ⏳ v0.0.1 |
| Analog joystick | ? | ✓ no partial or touch movement | ⏳ v0.0.1 |
| Rotary encoder KY-040 | ? | ✓ 20 steps per turn | ⏳ v0.0.1 |
| Rotary dialer | ? | ? undocumented | ⏳ v0.0.1 |
| IR receiver | ✓ 3-pin | ✓ sends any NEC code | ⏳ v0.0.1 |
| IR remote | ✓ 21 keys | ✓ 20 keys | ⏳ v0.0.1 |
| TMP36 temperature | ✓ slider, °C | ? | ⏳ v0.0.1 |
| NTC thermistor module | ? | ✓ temperature, beta | ⏳ v0.0.1 |
| LM35 temperature | ? | ? community chip, not in menu | ⏳ v0.0.1 |
| DS18B20 (1-Wire) | ? | ✓ beta; several per bus | ⏳ v0.0.1 |
| DHT22 temperature and humidity | ? | ✓ live sliders | ⏳ v0.0.1 |
| BMP180 pressure | ? | ✓ | ⏳ v0.0.1 |
| Ultrasonic, 3-pin (PING type) | ✓ draggable target | ? | ⏳ v0.0.1 |
| Ultrasonic HC-SR04 | ✓ draggable target | ✓ 2–400 cm | ⏳ v0.0.1 |
| PIR motion | ✓ drag an object | ✓ delay, inhibit, retrigger | ⏳ v0.0.1 |
| Gas sensor | ✓ drag a cloud | ✓ MQ2, ppm | ⏳ v0.0.1 |
| Photoresistor | ✓ brightness slider | ✓ module only; lux | ⏳ v0.0.1 |
| Photodiode | ✓ live control unconfirmed | ? | ⏳ v0.0.2 |
| Ambient light sensor (phototransistor) | ✓ live control unconfirmed | ? | ⏳ v0.0.2 |
| Flex sensor | ✓ live control unconfirmed | ? | ⏳ v0.0.1 |
| Force sensor | ✓ live control unconfirmed | ? | ⏳ v0.0.1 |
| Soil moisture sensor | ✓ live control unconfirmed | ? | ⏳ v0.0.1 |
| Tilt sensor / switch | ✓ live control unconfirmed | ? drawing only | ⏳ v0.0.1 |
| Sound sensor, big | ? | ? drawing only | ⏳ v0.0.1 |
| Sound sensor, small | ? | ? drawing only | ⏳ v0.0.1 |
| Flame sensor | ? | ? drawing only | ⏳ v0.0.1 |
| Heart-beat sensor | ? | ? drawing only | ⏳ v0.0.1 |
| Microphone | ? | ? undocumented | ⏳ v0.0.1 |
| MPU6050 motion (IMU) | ? | partly: XDA/XCL missing | ⏳ v0.0.1 |
| HX711 load cell | ? | partly: no channel B or gain | ⏳ v0.0.1 |
| MFRC522 RFID | ? | ✓ 6 preset cards | ⏳ v0.0.1 |
| DS1307 real-time clock | ? | ✓ 56 B NVRAM | ⏳ v0.0.1 |
| microSD card | ? library only, no part listed | ✓ FAT16; 8 MB web, 256 MB local | ⏳ v0.0.1 |
| micro:bit sensor controls (temperature, light, compass, tilt) | ✓ | ? | ⏳ v0.0.4 |

## Components — logic, integrated circuits, transistors, connectors, breadboards

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Breadboard, full size | ✓ | ✓ 63 rows | ✓ |
| Breadboard, small / half | ✓ 30 columns | ✓ counts unconfirmed | ✓ |
| Breadboard, mini | ✓ no power rails seen | ✓ counts unconfirmed | ✓ |
| Wire junction | ? | ✓ beta | ⏳ v0.0.1 |
| 8-pin header | ✓ | — | ⏳ later |
| Terminal blocks and other connectors | ? | — | ⏳ later |
| 741 op-amp | ✓ | — community chips only | ⏳ v0.0.2 |
| 555 timer | ✓ | — | ⏳ v0.0.2 |
| 556 dual timer | ✓ | — | ⏳ v0.0.2 |
| LM339 quad comparator | ✓ | — | ⏳ v0.0.2 |
| LM393 dual comparator | ✓ | — | ⏳ v0.0.2 |
| 4N35 optocoupler | ✓ | ? | ⏳ v0.0.2 |
| NPN transistor | ✓ | — | ⏳ v0.0.2 |
| PNP transistor | ✓ | — | ⏳ v0.0.2 |
| nMOS transistor | ✓ | — | ⏳ v0.0.2 |
| pMOS transistor | ✓ | — | ⏳ v0.0.2 |
| TIP120 Darlington | ✓ | — | ⏳ v0.0.2 |
| L293D H-bridge | ✓ | ? | ⏳ v0.0.2 |
| 74HC00 quad NAND | ✓ | ? | ⏳ v0.0.1 |
| 74HC02 quad NOR | ✓ | ? | ⏳ v0.0.1 |
| 74HC04 hex inverter | ✓ | ? | ⏳ v0.0.1 |
| 74HC08 quad AND | ✓ | ? | ⏳ v0.0.1 |
| 74HC10 triple 3-input NAND | ✓ | ? | ⏳ v0.0.1 |
| 74HC11 triple 3-input AND | ✓ | ? | ⏳ v0.0.1 |
| 74HC14 hex Schmitt inverter | ✓ | ? | ⏳ v0.0.1 |
| 74HC20 dual 4-input NAND | ✓ | ? | ⏳ v0.0.1 |
| 74HC21 dual 4-input AND | ✓ | ? | ⏳ v0.0.1 |
| 74HC27 triple 3-input NOR | ✓ | ? | ⏳ v0.0.1 |
| 74HC32 quad OR | ✓ | ? | ⏳ v0.0.1 |
| 74HC73 dual JK flip-flop | ✓ | ? | ⏳ v0.0.1 |
| 74HC74 dual D flip-flop | ✓ | ? | ⏳ v0.0.1 |
| 74HC75 4-bit latch | ✓ | ? | ⏳ v0.0.1 |
| 74HC86 quad XOR | ✓ | ? | ⏳ v0.0.1 |
| 74HC93 4-bit counter | ✓ | ? | ⏳ v0.0.1 |
| 74HC132 quad Schmitt NAND | ✓ | ? | ⏳ v0.0.1 |
| 74HC283 4-bit adder | ✓ | ? | ⏳ v0.0.1 |
| 74HC595 shift register | ✓ | ✓ chainable | ⏳ v0.0.1 |
| 74HC165 shift register | ? | ✓ chainable | ⏳ v0.0.1 |
| 74HC4017 decade counter | ✓ | ? | ⏳ v0.0.1 |
| CD4511 7-segment decoder | ✓ | ? | ⏳ v0.0.1 |
| PCF8574 I2C expander | ✓ | ? | ⏳ v0.0.1 |
| NLSF595 LED driver | ? | ✓ | ⏳ v0.0.1 |
| CD74HC4067 16-channel analog multiplexer | ? | ? community chip | ⏳ v0.0.2 |
| NOT gate (single) | ? | ✓ | ⏳ v0.0.1 |
| Buffer (single) | ? | ? not in menu | ⏳ v0.0.1 |
| AND gate (single) | ? | ✓ | ⏳ v0.0.1 |
| OR gate (single) | ? | ✓ | ⏳ v0.0.1 |
| XOR gate (single) | ? | ✓ | ⏳ v0.0.1 |
| NAND gate (single) | ? | ✓ | ⏳ v0.0.1 |
| NOR gate (single) | ? | ✓ | ⏳ v0.0.1 |
| XNOR gate (single) | ? | ✓ | ⏳ v0.0.1 |
| 2:1 multiplexer (single) | ? | ✓ | ⏳ v0.0.1 |
| D flip-flop (single) | ? | ✓ | ⏳ v0.0.1 |
| DR flip-flop (single) | ? | ✓ | ⏳ v0.0.1 |
| DSR flip-flop (single) | ? | ✓ | ⏳ v0.0.1 |
| SR flip-flop (single) | ? | ? not in menu | ⏳ v0.0.1 |
| Tiny Tapeout input block | ? | ✓ not in Add menu | ⏳ later |
| Tiny Tapeout 8-bit input block | ? | ✓ not in Add menu | ⏳ later |
| Tiny Tapeout output block | ? | ✓ not in Add menu | ⏳ later |
| Tiny Tapeout bidirectional block | ? | ✓ not in Add menu | ⏳ later |
| ESP-01 module | ? | ? board definition only | ⏳ v0.0.5 |
| Blues Notecarrier A | ? | ? board definition only | ⏳ later |

## Instruments

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Multimeter: volts and amperes | ✓ several per circuit | — | ✓ the current panel for every pin, resistor and LED, and any wire asked |
| Multimeter: resistance | ✓ | — | ⏳ v0.0.2 |
| Multimeter: diode, continuity, capacitance, AC | ? | — | ⏳ later |
| Oscilloscope | ✓ 1 channel; 10 µs–0.25 s/div | — community chips only | ⏳ v0.0.2 |
| Scope trigger, cursors, second channel, vertical setting | ? | — | ⏳ v0.0.2 |
| Function generator | ✓ 1 Hz–1 MHz, 0–10 V, square/sine/triangle | — community chips only | ⏳ v0.0.2 |
| Bench power supply | ✓ voltage and current limit, readouts | — | ⏳ v0.0.2 |
| Clock generator | ? | ✓ above 100 kHz slows | ⏳ v0.0.3 |
| Logic analyser | ? | ✓ 8 channels, edge/level trigger; no viewer | ⏳ v0.0.3 |
| Serial plotter | ✓ in the serial monitor | ✓ | ⏳ v0.0.1 |
| NeoPixel meter (frame rate, power) | ? | ✓ | ⏳ later |
| PIO debugger | ? | ✓ | ⏳ v0.0.4 |

## Simulation behaviour

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Runs real compiled firmware | ? | ✓ instruction by instruction | ✓ AVR, `.hex` and `.elf` |
| Analog solution: voltages and currents | ✓ accuracy unconfirmed | partly: basic only, no solver | partly: static circuits of resistors and LEDs |
| ADC reference follows the board | ? | partly: 5 V whatever the board | ⏳ v0.0.1 |
| Current, power and voltage drop | ✓ shown by meters and supply | — | partly: current and voltage, resistors and LEDs |
| LED over-current warning | ✓ measured current against 20 mA | — | ✓ above 20 mA |
| Damage or overload on other parts | ? | — | ⏳ v0.0.2 |
| Limits of every part changeable by the person, with defaults | ? | — | ⏳ v0.0.1 |
| Damage to boards, pins, wires and breadboards | ? | — | ⏳ v0.0.2 |
| Battery or supply short circuit | ? | — | partly: two supply pins of the Uno joined; batteries ⏳ v0.0.2 |
| Reverse polarity warning | ✓ | — | partly: an LED more than 4 V in reverse |
| Too little voltage or current warning | ✓ | — | ⏳ v0.0.2 |
| Unconnected part warning | ✓ | ✓ diagram linter | ⏳ v0.0.3 |
| Switch bounce | ? | ✓ can be turned off | ⏳ v0.0.1 |
| Electrical noise, floating-pin randomness | ? | ? | ⏳ later |
| Component tolerance, temperature drift | ? | ? | ⏳ later |
| Speed indication and simulated time | ? | ✓ time and % of real time | ✓ |
| Simulation speed control | ? | ? | ⏳ later |
| Run, restart, stop, pause | ✓ start and stop; debugger pause | ✓ | ✓ |
| Interactive controls while running | ✓ | ✓ popups, keyboard, touch | ✓ push button: pointer, Space, kept pressed |
| Editing the circuit while running | — | ? | ⏳ later |
| Simulation without a microcontroller | ✓ | ? | ⏳ v0.0.2 |
| EEPROM or flash kept between runs | partly: untested | ? SD write-back only | ⏳ v0.0.1 |
| Deterministic simulated time | ? | ✓ | ✓ |
| Instruction-rate cap (CPU speed) | ? | partly: near 8 MHz on ESP32 | ⏳ v0.0.5 |
| Stated accuracy limit | ✓ called an approximation | ✓ basic analog support | partly: a model card per part |

## Editor

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Pictorial breadboard view | ✓ | ✓ | ✓ |
| Schematic view | ✓ generated; editing not seen | — | ⏳ v0.0.2 |
| Component list view | ✓ designator, quantity, settings | ? | ⏳ v0.0.3 |
| Parts panel with categories | ✓ Basic or All | ✓ 9 categories; no MCU boards | ✓ with pictures |
| Component search | ✓ | partly | ✓ Turkish or English, and by value |
| Edit part properties in a panel | ✓ rename, hide label | partly: many only in diagram.json | ✓ name, colour, ohms |
| Hide a part | ? | ✓ | ⏳ later |
| Wiring by clicking or dragging | ✓ drag | ✓ click pin to pin | ✓ both, and with the keyboard |
| Wire bending and nodes | ✓ | ✓ orthogonal only | ✓ any angle |
| Wire colours | ✓ keys 0–9 | ✓ automatic and keys | ✓ chosen in the panel; no keys |
| Wire types (jumper, alligator clip) | ✓ | ? | ⏳ v0.0.1 |
| Hidden wires | ? | ✓ | ⏳ later |
| Delete parts and wires | ✓ | ✓ | ✓ |
| Snapping to grid and breadboard | ? | ✓ 2.54 / 1.27 mm, rulers | ✓ 2.54 mm for boards, holes for parts |
| Rotation | ✓ 30° steps | ✓ 90° or any angle | ✓ 90° steps |
| Mirror / flip | ? | ? | ⏳ later |
| Move with arrow keys | ? | ✓ | ✓ |
| Undo / redo | ? | ✓ | ✓ |
| Duplicate | ✓ | ✓ | ⏳ v0.0.1 |
| Copy and paste between projects | ? | ✓ with internal wires | ⏳ v0.0.1 |
| Multi-select | ✓ Shift | ✓ Shift+click | ⏳ v0.0.1 |
| Box selection | ? | ? | ⏳ v0.0.1 |
| Zoom, pan, zoom to fit | ✓ | ✓ | ✓ |
| Full screen; part help from the canvas | ? | ✓ | ⏳ later |
| Notes and text annotations | ✓ notes, show/hide | ✓ text part | partly: kept from an import; writing one ⏳ v0.0.1 |
| Pin names on hover | ? | ✓ | ✓ |
| Edit the diagram as text | ? | ✓ | ⏳ v0.0.1 |
| Keyboard shortcuts | ✓ | ✓ | ✓ |
| Rename the design in place | ✓ | ✓ rename | partly: by "save as" only; in place ⏳ v0.0.1 |
| Starters: circuits without a board | ✓ | ? | ⏳ v0.0.2 |
| Starters: Arduino Uno family | ✓ with code | ✓ templates | ✓ thirteen Uno examples; Nano and Mega ⏳ v0.0.1 |
| Starters: I2C | ✓ LCD, clock display | ? | ⏳ v0.0.1 |
| Starters: micro:bit | ✓ with code | ? | ⏳ v0.0.4 |
| Starters: Pico | ? | ✓ | ⏳ v0.0.4 |
| Starters: ESP32 | ? | ✓ | ⏳ v0.0.5 |
| Starters: STM32 | ? | ✓ C031, L031 | ⏳ v0.0.6 |
| Starters: circuit assemblies (lead to 3D design) | ✓ | ? | ⏳ later |
| Guided lessons | ✓ circuits, Arduino, micro:bit | ? | ⏳ later |
| Dark mode | ? | ✓ | ✓ in the first window |
| Interface languages | ✓ 16 entries, incl. Turkish | ? English seen only | ✓ Turkish, English in the first window |
| Mobile and tablet | partly: iPad app had no circuits (2020) | ? | ⏳ later |

## Code

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Block coding (Arduino, ATtiny) | ✓ | — | ⏳ v0.0.1 |
| Block categories and set | ? (third party says six categories) | — | ⏳ v0.0.1 |
| I2C display blocks | ✓ | — | ⏳ v0.0.1 |
| Blocks and generated text side by side | ✓ | — | ⏳ v0.0.1 |
| micro:bit blocks | ✓ | ? | ⏳ v0.0.4 |
| micro:bit Python (MakeCode style) | ✓ not MicroPython | ? | ⏳ v0.0.4 |
| micro:bit blocks and Python side by side | ✓ | ? | ⏳ v0.0.4 |
| Text back to blocks | — micro:bit; ? Arduino | — | ⏳ later |
| JavaScript editor | ? | ? | ⏳ later |
| Text editor (Arduino C++) | ✓ one sketch per board | ✓ Monaco | ✓ |
| Board selector for code | ✓ per board | ? | ⏳ v0.0.1 |
| Several source files | ? (third party says —) | ✓ new, upload, rename, delete | partly: kept and compiled, one shown in the editor; the rest ⏳ v0.0.1 |
| Autocomplete | ? | ✓ with #include hints | ⏳ v0.0.1 |
| Format code | ? | ✓ | ⏳ later |
| Compile errors shown in the editor | ✓ | ✓ F8 jumps | ✓ listed by line, the usual ones explained |
| Editor font size | ✓ 3 sizes | ? | ⏳ later |
| Compiling | ? where it runs | ✓ cloud; queue, paid fast builds | ✓ local arduino-cli, a separate program |
| MicroPython | ? | ✓ Pico, ESP32 | ⏳ v0.0.4 |
| CircuitPython | ? | ✓ Pico, Franzininho WiFi | ⏳ v0.0.4 |
| ESP-IDF | ? | ✓ | ⏳ v0.0.5 |
| Pico SDK | ? | ✓ | ⏳ v0.0.4 |
| STM32 HAL | ? | ✓ | ⏳ v0.0.6 |
| Rust | ? | partly: local build only | ⏳ later |
| Zephyr, NuttX, Sming | ? | partly: local build only | ⏳ later |
| Assembly source | ? | ? listing view only | ⏳ later |
| Upload to a real board from the tool | ? | partly: beta; boards unconfirmed | ⏳ v0.0.6 off by default |
| ESP32 custom partitions | ? | ✓ web only | ⏳ v0.0.5 |

## Libraries

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Built-in Arduino libraries | ✓ picker of 14 | ✓ from the core | partly: compiled if the AVR core has them; no list, none tried in the window; ⏳ v0.0.1 |
| Arduino Library Manager | ? | ✓ | ⏳ v0.0.1 |
| libraries.txt with versions | ? | ✓ | ⏳ v0.0.1 (read at import only) |
| Custom library upload | partly: paste source into sketch | ✓ paid | ⏳ v0.0.1 |
| Local libraries folder | ? | partly: undocumented | ⏳ v0.0.1 |
| micro:bit Python modules | partly: built-in only | ? | ⏳ v0.0.4 |
| CircuitPython libraries | ? | ✓ Adafruit bundle | ⏳ v0.0.4 |
| MicroPython packages | ? | partly: mpremote, VS Code | ⏳ v0.0.4 |
| ESP-IDF components in the editor | ? | ? | ⏳ v0.0.5 |

## Debugging

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Breakpoints | ✓ | partly: web beta, AVR only | ⏳ v0.0.3 |
| Resume and step | ✓ one line | ✓ over, into, out (AVR beta) | ⏳ v0.0.3 |
| Variables, call stack, registers | partly: hover a variable | ✓ AVR beta | ⏳ v0.0.3 |
| micro:bit debugger | ✓ breakpoints | ? | ⏳ v0.0.4 |
| GDB from the web page | ? | ✓ Arduino, Pico | ⏳ v0.0.3 |
| GDB from VS Code | ? | ✓ AVR, ESP32 | ⏳ v0.0.3 |
| GDB server from the command line | ? | ✓ | ⏳ v0.0.3 |
| Serial monitor, send and receive | ✓ | ✓ | ✓ window and command line |
| Serial options: line ending, baud, timestamps, log | ? | ✓ line ending, auto baud on AVR | partly: line ending and times; the program's baud; log ⏳ v0.0.1 |
| Terminal mode (ANSI colours) | ? | ✓ | ⏳ v0.0.1 |
| WiFi packet capture (PCAP) | ? | ✓ | ⏳ v0.0.5 |
| Chip console and API tracing | ? | ✓ | ⏳ v0.0.5 |
| Profiler | ? | partly: undocumented | ⏳ later |
| RFC2217 serial server | ? | ✓ VS Code | ⏳ later |
| Heap monitoring (ESP-IDF) | ? | ✓ | ⏳ later |
| Problem icons on the part | ✓ | ? | ✓ |

## Import and export

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Export Arduino .ino | ✓ | ✓ in the project ZIP | ✓ |
| Export the whole project | ? | ✓ ZIP | ✓ ZIP for Wokwi, or the project folder |
| Import a project ZIP | ? | ? | ✓ a ZIP downloaded from Wokwi |
| Import sketch and other files | ? paste only | ✓ upload | ✓ `.ino`, `.hex`, `diagram.json`, `prova.json` |
| diagram.json import and export | ? | ✓ | ✓ |
| wokwi.toml | ? | ✓ VS Code/CLI | ✓ import |
| Load ready .hex / .elf | ? | ✓ | ✓ window: `.hex`; command line: both |
| Load .uf2 | ? | ✓ | ⏳ v0.0.4 |
| Load .bin / flasher_args.json | ? | ✓ | ⏳ v0.0.5 |
| Export compiled firmware (.hex for AVR) | ? | ✓ compiled firmware | ✓ |
| Export UF2 | ? | ✓ | ⏳ v0.0.4 |
| Export ELF and assembly listing | ? | ✓ | ⏳ v0.0.3 |
| Export micro:bit .hex | ✓ | ? | ⏳ v0.0.4 |
| Export PCB .brd (Eagle) | ✓ | ? | ⏳ v0.0.3 |
| Send to Autodesk Fusion | ✓ | ? | ✗ a closed product's own door; .brd serves the need |
| Export circuit image | ✓ format not stated | ? | ⏳ v0.0.3 |
| Export schematic PDF | ✓ | ? | ⏳ v0.0.3 |
| Export parts list CSV | ✓ | ? | ⏳ v0.0.3 |
| Export netlist and SPICE | ? | ? | ⏳ v0.0.7 |
| Export Gerber | ? | ? | ⏳ v0.0.9 |
| Export a KiCad project | ? | ? | ⏳ v0.0.9 |
| Import a KiCad or Eagle project (BRD, schematic) | ? | ? | ⏳ v0.0.10 |
| Import a circuit (netlist, Tinkercad, Fritzing) | ? | ? | ⏳ later |
| VCD export | ? | ✓ | ⏳ v0.0.3 |
| Screenshot of displays (PNG) | ? | ✓ CLI and scenarios | ⏳ v0.0.3 |
| SD card image or folder in and out | ? | ✓ CLI/VS Code | ⏳ v0.0.1 |
| Load a custom board file | ? | ✓ board.json + SVG | ⏳ v0.0.5 |
| Simulate PlatformIO or ESP-IDF builds | ? | partly: build output only | ⏳ later |

## Extending

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Custom chips in C | ? | ✓ beta, WebAssembly | ⏳ v0.0.5 |
| Custom chips in other languages | ? | partly: any WASM; Verilog alpha | ⏳ v0.0.5 |
| Chip API: digital pins | ? | ✓ | ⏳ v0.0.5 |
| Chip API: analog | ? | partly: 0–5 V | ⏳ v0.0.5 |
| Chip API: I2C, SPI, UART devices | ? | ✓ | ⏳ v0.0.5 |
| Chip API: virtual time and timers | ? | ✓ | ⏳ v0.0.5 |
| Chip API: framebuffer display | ? | ✓ | ⏳ v0.0.5 |
| Chip API: attributes and controls | ? | ✓ | ⏳ v0.0.5 |
| Chip API: microcontroller introspection | ? | partly: undocumented | ⏳ v0.0.5 |
| Compile a chip locally | ? | ✓ | ⏳ v0.0.5 |
| Chips and boards by GitHub reference | ? | ✓ | ⏳ v0.0.5 |
| diagram.json "dependencies" | ? | ? undocumented | ⏳ v0.0.5 |
| Custom board definitions | ? | ✓ | ⏳ v0.0.5 |
| Public API or plugins | ? | ? | ⏳ later |
| Open source | — proprietary Autodesk service | partly: building blocks only; app closed | ⏳ v0.0.0 |

## Automation

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Command line, headless run | ? | ✓ runs in Wokwi's cloud, token | partly: runs a compiled program, not a project |
| Run options (expect/fail text, timeout, outputs) | ? | ✓ | ⏳ v0.0.3 |
| Diagram linter | ? | ✓ | ⏳ v0.0.3 |
| Scripted scenarios (YAML) | ? | ✓ alpha | ⏳ v0.0.3 |
| Set part controls from a script | ? | partly: the documented parts | ⏳ v0.0.3 |
| Screenshot comparison | ? | ✓ | ⏳ v0.0.3 |
| CI (GitHub Actions, GitLab) | ? | ✓ minute quotas | ⏳ v0.0.3 |
| CI on your own premises | ? | partly: on request | ⏳ v0.0.3 |
| VS Code extension | ? | ✓ licence needed | ⏳ later |
| JetBrains plugin | ? | ✓ | ⏳ later |
| MCP server | ? | partly: experimental | ⏳ later |
| Agent skills | ? | ✓ | ⏳ later |
| idf.py integration | ? | ✓ ESP-IDF 6+ | ⏳ later |

## Sharing, projects, classrooms, accounts, collaboration, embedding

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Edit and simulate without an account | partly: public viewer only | ✓ | ✓ |
| Save, save a copy, rename | ✓ autosave | ✓ | partly: save and save as; no autosave |
| Accounts | ✓ needed to edit | ✓ optional; age 13+ | ⏳ later, self-hosted first (madde 30) |
| Cloud saving and dashboard | ✓ | ✓ | ⏳ later, self-hosted first (madde 30) |
| Privacy levels / unlisted projects | ✓ private, link, public | partly: unlisted is paid | ⏳ later, self-hosted first (madde 30) |
| Share by link | ✓ | ✓ | ⏳ later, self-hosted first (madde 30) |
| Public gallery and search | ✓ | ✓ featured and latest | ⏳ later, self-hosted first (madde 30) |
| Copy someone's public design | ✓ licence can forbid | ? save a copy exists | ⏳ later, self-hosted first (madde 30) |
| Locked projects | ? | ? | ⏳ later, self-hosted first (madde 30) |
| Version history | partly: class activities | ? | ⏳ later, self-hosted first (madde 30) |
| Invite collaborators with edit rights | ✓ | ? | ⏳ later, self-hosted first (madde 30) |
| Real-time collaboration (shared cursors, chat) | — (2021 text) | ? | ⏳ later |
| Embed in a web page | ✓ read-only viewer | ? experimental viewer URL | ⏳ later |
| Classrooms | ✓ up to 250 students, co-teachers | ✓ paid; class management unconfirmed | ⏳ later, self-hosted first (madde 30) |
| Students without e-mail | ✓ | ? | ⏳ later, self-hosted first (madde 30) |
| Safe mode for children | ✓ | ? | ⏳ later, self-hosted first (madde 30) |
| Class activities and student work | ✓ | ? | ⏳ later, self-hosted first (madde 30) |
| Google Classroom add-on | ✓ | ? | ⏳ later, self-hosted first (madde 30) |
| Tiny Tapeout (design to silicon) | ? | ✓ | ⏳ later |
| Hide your name in the editor extension | ? | ✓ VS Code | ⏳ later |

## Price and limits

| Capability | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| Free to use | ✓ | partly: EUR 0 plan, personal non-commercial | ⏳ v0.0.0 |
| Paid feature plans | — | ✓ EUR 7, 12, 25 a month; classroom | — none |
| Build, CI and project quotas | ? | ✓ CI 50–2000 min per 30 days | — none |
| Private projects free of charge | ✓ | — | ✓ files on your own disk |
| Commercial use free of charge | ? | — | ⏳ v0.0.0 |
| No broad licence taken over your work | ? | — broad, sublicensable | ✓ none taken |
| No telemetry | ? | — terms allow it | ✓ none in it |
| Works offline | ? | partly: VS Code, Pro only | ✓ but for the first download of `arduino-cli` |
| Runs in a web browser | ✓ WebGL | ✓ | ⏳ later |

## KiCad and EasyEDA: circuit and board design

The second bar (madde 51o), taken on after the first; versions are those of
[roadmap.md](roadmap.md). EasyEDA means the Pro edition; Standard is named where it differs.
"11:" marks what is announced for KiCad 11 and is not in the stable 10.0.9. A "?" means the
research did not confirm it, not that the program lacks it.

Neither KiCad nor EasyEDA runs compiled microcontroller firmware by itself. Third parties offer
add-ons for it, named in the Simulation table.

### Schematic

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Editable schematic | ✓ | ✓ | ⏳ v0.0.7 |
| Schematic and board kept in step, both ways | ✓ with cross-probing | ? | ⏳ v0.0.8 |
| Wires, junctions and net labels | ✓ local, global, hierarchical labels | ✓ with off-page connectors | ⏳ v0.0.7 |
| Several sheets and buses | ✓ | ✓ up to 500 pages (vendor figure) | ⏳ v0.0.10 |
| Hierarchical sheets | ✓ a sheet can be reused | ✓ multi-level; Standard — | ⏳ v0.0.10 |
| Reusable circuit and layout blocks | ✓ new in 10 | ✓ | ⏳ v0.0.10 |
| Automatic part numbering | ✓ | ✓ Standard ? | ⏳ v0.0.7 |
| Net classes | ✓ | ? | ⏳ v0.0.8 |
| Assembly variants | ✓ new in 10 | ✓ | ⏳ v0.0.11 |
| Choose which pin goes to which pad | — matched by number; 11: mapping | ? | ⏳ v0.0.7 |

### Parts and libraries

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Ready symbols and footprints | ✓ thousands; exact total ? | ✓ over 1.4 million (vendor figure) | ⏳ v0.0.7, for the parts the simulator has |
| One part joins symbol, footprint and 3D body | ✓ | ✓ | ⏳ v0.0.7 |
| Symbol and footprint editors | ✓ | partly: symbols; footprint editor ? | ⏳ v0.0.10 |
| Personal, team or project libraries | ✓ global and per project | ✓ personal and team | ⏳ v0.0.10 personal and project; team later (madde 30) |
| Public library fed by users | ? | ✓ | ⏳ later, self-hosted first (madde 30) |
| Database libraries; reading other tools' libraries | ✓ both | ? | ⏳ v0.0.12 |
| Supplier part numbers on a part | partly: fields you fill in | ✓ LCSC number with datasheet and price | ⏳ v0.0.9 |
| Live supplier stock and price in the editor | ? | partly: price; users report stock mismatches | ✗ needs a supplier's service and catalogue, which EON Prova does not collect |
| Whole library usable offline | ? | partly: about 10,000 common parts | ⏳ v0.0.7, for its own parts |
| Library licence leaves your design free | ✓ CC-BY-SA 4.0 with a design exception | ? no clause on use elsewhere; copying restricted | ⏳ v0.0.7 |

### Board

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Routing by hand with collision handling | ✓ highlight, walk around | ✓ | ⏳ v0.0.8 |
| Push-and-shove routing | ✓ | ✓ Standard — | ⏳ v0.0.11 |
| Two copper layers with vias | ✓ | ✓ | ⏳ v0.0.8 |
| Four and more copper layers | ✓ up to 32 | ✓ maximum ?; Standard up to 6 | ⏳ v0.0.11 |
| Blind, buried and micro vias | ✓ | partly: blind and buried; micro ? | ⏳ v0.0.11 |
| Stackup with materials and thickness | ✓ | ? | ⏳ v0.0.11 |
| Differential pairs and length matching | ✓ | ✓ Standard partly | ⏳ v0.0.11 |
| Copper areas | ✓ | ✓ | ⏳ v0.0.8 |
| Teardrops and via stitching | ✓ teardrops; stitching from 11 | partly: teardrops; stitching ? | ⏳ v0.0.10 |
| Built-in autorouter | — finishes one track only | ✓ two engines | ⏳ later: very large; an outside program comes first |
| Autorouting by an outside program | ✓ DSN out, SES in | ✓ DSN out, SES in | ⏳ v0.0.10 |
| Panels | ? | ✓ | ⏳ v0.0.10 |
| Several boards in one project | — an open request | ✓ | ⏳ v0.0.12 |
| Flexible boards | ? rigid-flex regions are an open request | ✓ | ⏳ v0.0.12 |
| Calculators (track width, via, regulator and others) | ✓ nine | ? | ⏳ v0.0.8 |

### Checking

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Electrical rule check | ✓ | partly: design check; a full one ? | ⏳ v0.0.7 |
| Design rule check | ✓ | ✓ | ⏳ v0.0.8 |
| Ready rule limits per manufacturer | ? | ? | ⏳ v0.0.8 |
| Own design rules | ✓ rule language and graphical editor | ✓ per net | ⏳ v0.0.10 |
| Viewer for the manufacturing files | ✓ Gerber and drill | ? | ⏳ v0.0.9 preview |

### 3D

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| 3D view of the board | ✓ | ✓ | ⏳ v0.0.8 |
| STEP export of the board | ✓ | ✓ Standard — | ⏳ v0.0.11 |
| Other 3D formats | ✓ VRML, GLB, STL and others | ✓ OBJ | ⏳ v0.0.12 |
| Enclosure drawn from the board | ? | ✓ with STL, STEP and OBJ export; Standard — | ⏳ v0.0.12 |

### Manufacturing

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Gerber and drill files | ✓ Gerber X2; Excellon or X2 drill | ✓ | ⏳ v0.0.9 |
| Placement (pick-and-place) file | ✓ | ✓ CSV | ⏳ v0.0.9 |
| Parts list (BOM) | ✓ | ✓ CSV, XLSX | ⏳ v0.0.3 |
| Export presets per manufacturer | ? | ? | ⏳ v0.0.9 |
| IPC-2581 and ODB++ | ✓ both | partly: ODB++; IPC-2581 ?; Standard — | ⏳ v0.0.11 |
| PDF, SVG or DXF drawings of the board | ✓ | partly: PDF and DXF; SVG in Standard only | ⏳ v0.0.9 |
| Order sent to a manufacturer from the editor | — community plugins only | ✓ one step to JLCPCB | ✗ the program sends nothing; you upload the files |
| Assembly and prototype builds | — | ✓ JLCPCB assembly; 2 free prototypes a month | — none: a manufacturer's service |

### Simulation

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Runs compiled microcontroller firmware by itself | — only through a third-party add-on (PCBSim: ESP32; STM32 in progress) | — a third-party extension claims it, not verified | partly: Arduino Uno |
| Buttons and displays live during a run | ? | partly: entry-level real-time engine (SimulIDE) | partly: buttons and LEDs; displays ⏳ v0.0.1 |
| SPICE circuit simulation with waveforms | ✓ ngspice | ✓ NGSpice | ⏳ v0.0.2 |
| AC, noise, S-parameter and other analyses | ✓ | partly: AC and others; full list ? | ⏳ v0.0.12 |
| Your own SPICE and IBIS models | ✓ both | partly: SPICE; IBIS — | ⏳ v0.0.12 |

### Import and export

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Documented, open project format | ✓ versioned text | ✓ public reference with JSON Schema | ✓ JSON Schema; public with the release |
| Import KiCad projects | ✓ its own format | ✓ below version 10 | ⏳ v0.0.10 |
| Import Eagle projects | ✓ 6 and later | ✓ 6 and later | ⏳ v0.0.10 |
| Import a person's own EasyEDA project | ✓ Standard and Pro files | ✓ its own format | ⏳ v0.0.10 |
| Import Altium | ✓ | ✓ ASCII only | ⏳ v0.0.12 |
| Import PADS, Allegro, CADSTAR, OrCAD, LTspice | ✓ OrCAD from 11 | partly: PADS, Allegro, OrCAD; others ? | ⏳ v0.0.12 |
| Export a KiCad project | ✓ its own format | — | ⏳ v0.0.9 |
| Export to Altium or PADS | ? | ✓ fidelity not guaranteed | ⏳ v0.0.12 |
| Export netlist and SPICE netlist | ✓ | partly: board netlist; SPICE ? | ⏳ v0.0.7 |
| Export schematic PDF | ? | ✓ | ⏳ v0.0.3 |

### Automation

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Command line for checks and exports | ✓ kicad-cli | ✓ claimed by the vendor; extent ? | ⏳ v0.0.9 |
| Scripting and installable extensions | ✓ IPC API, content manager | ✓ JavaScript, marketplace | ⏳ v0.0.12, after the sandbox design (madde 4) |

### Working together, platforms and price

| Capability | KiCad | EasyEDA | EON Prova |
|---|---|---|---|
| Git built into the program | ✓ | ? | ⏳ v0.0.12 |
| Visual compare and merge of designs | — in 10; 11: added | ? | ⏳ v0.0.12 |
| Version history | ✓ through Git | ✓ | ⏳ later, self-hosted first (madde 30) |
| Teams and editing together | ? | partly: teams and permissions; not the same document at once | ⏳ later, self-hosted first (madde 30) |
| Works offline without an account | ? | partly: fewer parts, no collaboration | ✓ |
| Runs in a web browser | — no web version found | ✓ | ⏳ later |
| Windows desktop program | ✓ | ✓ | ✓ not published yet |
| Linux and macOS desktop programs | ✓ | ✓ | ⏳ later |
| Turkish interface | partly: about 55–59 % in older figures | — none seen | ✓ in the first window |
| Free, commercial use included | ✓ | ✓ free plan | ⏳ v0.0.0 |
| Paid plans | — | ✓ US$19.9 a month, paid yearly | — none |
| Open source | ✓ GPL | partly: simulation engine source published | ⏳ v0.0.0 |

## Beyond Tinkercad and Wokwi

What the plan promises on top of the bar of madde 51a.

| Capability | EON Prova |
|---|---|
| Real firmware together with a real analog circuit in one simulation | ⏳ v0.0.2 |
| The same input gives a bit-identical result on every run and system | partly: Windows and WebAssembly; others unconfirmed |
| Every model documents its equation, range and what it leaves out, and says "not validated" until measured | ✓ for the parts that exist |
| An instrument never changes the circuit it watches: meters | ✓ engine readings have no effect |
| An instrument never changes the circuit it watches: oscilloscope | ⏳ v0.0.2 |
| Any number of different boards in one circuit | ⏳ v0.0.1 |
| Works offline, with no account and no telemetry | ✓ but for the first download of `arduino-cli` |
| Currents and warnings with numbers on microcontroller pins | ✓ |
| The engine as a library, a command line and WebAssembly | partly: WebAssembly checked by hand |
| The machine the board controls (conveyor, robot, PLC line) | ⏳ later |

## Deliberately not

| What | Why |
|---|---|
| Send to Autodesk Fusion | It is a closed product's own door; `.brd` export serves the same need. |
| Paid feature plans, build quotas | The tool is free and runs on your machine. The paid licences of madde 51g come last and are about closed use, not features. |
| Telemetry | Absent, not switched off. |
| A service hosted by the project | Accounts, sharing and classrooms hold personal data and content; nothing is hosted before madde 30's gate. A person or school runs the server edition first. |
| Rival artwork, code and text | The table records facts; nothing is copied. |

## Sources

- Tinkercad: `https://www.tinkercad.com/help-center/`, `https://www.tinkercad.com/blog/`,
  `https://www.tinkercad.com/embed/` (public viewer), `https://www.tinkercad.com/learn/circuits`,
  `https://www.tinkercad.com/search`, `https://www.tinkercad.com/circuits`,
  `https://www.tinkercad.com/terms`
- Third party (Tinkercad rows marked so): `https://zbotic.in/`, `https://mjvo.github.io/tutorials/`,
  `https://medium.com/@scientiffic/`
- Wokwi: `https://docs.wokwi.com` (repository `wokwi/wokwi-docs`), `https://wokwi.com/` (editor,
  pricing, classroom, platform, licence and terms pages), `https://wokwi.com/api/chips/wokwi-api.h`,
  `https://wokwi.github.io/wokwi-boards/boards.json`
- Repositories: `wokwi/wokwi-cli` (commit `ef93c18`), `wokwi/wokwi-boards`, `wokwi/wokwi-elements`
- KiCad, read 26 December 2026: `https://docs.kicad.org/10.0/en/` (`eeschema`, `pcbnew`,
  `kicad`, `introduction`, `cli`, `pcb_calculator`, `gerbview`), `https://www.kicad.org/`
  (release posts for 10.0.0, 10.0.9 and 11.0.0 RC1, the 2026 fund drive, library licence and
  download, system requirements), `https://dev-docs.kicad.org/en/` (file formats, import
  formats, IPC API), `https://forum.kicad.info/t/post-v10-new-features-and-development-news/66611`,
  `https://forum.kicad.info/t/pcbsim-simulate-your-kicad-board-with-real-firmware-before-ordering-it/72663`,
  `https://gitlab.com/kicad/code/kicad` (open issues, `LICENSE.README`),
  `https://hosted.weblate.org/projects/kicad/`
- EasyEDA, read 26 December 2026 without an account and without opening either editor. **The
  pages were read through a summarising tool**, so check the page before quoting one:
  `https://prodocs.easyeda.com/en/` (introduction, Standard and Pro comparison, schematic, PCB,
  library, client, collaboration, simulation, import and export, format, API),
  `https://docs.easyeda.com/en/` (Standard), `https://easyeda.com/pricing`,
  `https://easyeda.com/page/download`, `https://easyeda.com/page/legal`,
  `https://github.com/easyeda/easyeda-format-skill`,
  `https://github.com/Litz-Sim/litz-easyeda` (third party), `https://jlcpcb.com/help/`,
  `https://lcsc.com/blog/smarter-pcb-design-easyeda/`

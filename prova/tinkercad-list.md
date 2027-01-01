# Everything Tinkercad Circuits has: the gate for the first alpha

Owner's order of 27 December 2026: **no alpha before every row here is done.** Test
builds are published before that as prereleases `v0.0.0-test.N` (1 January 2027). The list is the
owner's: 114 components and 68 starter circuits. The names are those of Tinkercad's Turkish interface.

## When a component is done

All of it, not some of it:

1. drawn so that it is recognised, with its pins named as on the real part, light and dark;
2. every property and every control Tinkercad offers for it (a value, a colour, a slider while it runs), and at
   least the same behaviour; what Tinkercad does is looked up or tried, not remembered;
3. simulated from its datasheet or a stated model, with a model card and its limits;
4. wired on a breadboard or freely, saved, opened, and exported to Wokwi where Wokwi has it;
5. in the current panel, and warned about when it is misused;
6. tested: digital parts against the datasheet's timing, analog ones against ngspice or a calculation;
7. tried once by hand in the real window.

A starter circuit is done when a circuit for the same purpose, **built and written by us**, opens from the start
screen, runs, and does what its name says. Circuits, texts and pictures of Tinkercad are not copied.

## Order

Stage 0 is there. 1: works with the solver of today (switches, resistances, digital chips, displays, batteries).
2: needs the analog solver that follows time. 3: other processors. Stages 1 and 2 run side by side; stage 2 starts
with the solver itself. A starter circuit comes with the last component it needs.

State: ✓ done by the seven points · ◐ there, not all seven points checked · ⏳ to do.

## Components

### General (6)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | Direnç | 0 | ◐ |
| 2 | Kondansatör | 2 | ⏳ |
| 3 | Polarize Kondansatör | 2 | ⏳ |
| 4 | Diyot | 2 | ⏳ |
| 5 | Zener Diyot | 2 | ⏳ |
| 6 | İndüktör | 2 | ⏳ |

### Input (20)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | Basmalı Buton | 0 | ◐ |
| 2 | Potansiyometre | 1 | ⏳ |
| 3 | Sürgülü Anahtar | 1 | ⏳ |
| 4 | Fotorezistör | 1 | ⏳ |
| 5 | Fotodiyot | 2 | ⏳ |
| 6 | Ortam Işığı Sensörü [Fototransistör] | 2 | ⏳ |
| 7 | Esnek Sensör | 1 | ⏳ |
| 8 | Kuvvet Sensörü | 1 | ⏳ |
| 9 | Kızılötesi Sensör | 1 | ⏳ |
| 10 | Ultrasonik Mesafe Sensörü | 1 | ⏳ |
| 11 | Ultrasonik Mesafe Sensörü (4 pinli) | 1 | ⏳ |
| 12 | PIR Sensörü | 1 | ⏳ |
| 13 | Toprak Nem Sensörü | 1 | ⏳ |
| 14 | Eğim Sensörü | 1 | ⏳ |
| 15 | Sıcaklık Sensörü [TMP36] | 1 | ⏳ |
| 16 | Gaz Sensörü | 1 | ⏳ |
| 17 | Tuş Takımı 4x4 | 1 | ⏳ |
| 18 | DIP Anahtarı DPST | 1 | ⏳ |
| 19 | DIP Anahtarı SPST x 4 | 1 | ⏳ |
| 20 | DIP Anahtarı SPST x 6 | 1 | ⏳ |

### Output (25)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | LED | 0 | ◐ |
| 2 | LED RGB | 1 | ⏳ |
| 3 | Ampul | 1 | ⏳ |
| 4 | NeoPixel | 1 | ⏳ |
| 5 | NeoPixel Ring 12 | 1 | ⏳ |
| 6 | NeoPixel Ring 16 | 1 | ⏳ |
| 7 | NeoPixel Ring 24 | 1 | ⏳ |
| 8 | NeoPixel Şerit 4 | 1 | ⏳ |
| 9 | NeoPixel Şerit 6 | 1 | ⏳ |
| 10 | NeoPixel Şerit 8 | 1 | ⏳ |
| 11 | NeoPixel Şerit 10 | 1 | ⏳ |
| 12 | NeoPixel Şerit 12 | 1 | ⏳ |
| 13 | NeoPixel Şerit 16 | 1 | ⏳ |
| 14 | NeoPixel Şerit 20 | 1 | ⏳ |
| 15 | Titreşim Motoru | 2 | ⏳ |
| 16 | DC Motor | 2 | ⏳ |
| 17 | Enkoderli DC Motor | 2 | ⏳ |
| 18 | Mikro Servo | 1 | ⏳ |
| 19 | Hobi Amaçlı Redüktörlü Motor | 2 | ⏳ |
| 20 | Piezo | 1 | ⏳ |
| 21 | Kızılötesi Uzaktan Kumanda | 1 | ⏳ |
| 22 | 7 Segmentli Ekran | 1 | ⏳ |
| 23 | LCD 16 x 2 | 1 | ⏳ |
| 24 | LCD 16 x 2 (I2C) | 1 | ⏳ |
| 25 | 7 Segmentli Saat Ekranı | 1 | ⏳ |

### Power (4)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | 9 V Pil | 1 | ⏳ |
| 2 | 1,5 V Pil | 1 | ⏳ |
| 3 | 3 V Düğme Pil | 1 | ⏳ |
| 4 | Güneş Pili | 2 | ⏳ |

### Everyday objects (6)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | Patates Pili | 1 | ⏳ |
| 2 | Limon Pili | 1 | ⏳ |
| 3 | Grafit Kalem | 1 | ⏳ |
| 4 | Silgi | 1 | ⏳ |
| 5 | Ataş | 1 | ⏳ |
| 6 | Banana | 1 | ⏳ |

### Breadboards (3)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | Breadboard | 0 | ◐ |
| 2 | Breadboard Küçük | 0 | ◐ |
| 3 | Breadboard Mini | 0 | ◐ |

### Microcontrollers (4)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | mikro:bit | 3 | ⏳ |
| 2 | Bağlantı kartlı micro:bit | 3 | ⏳ |
| 3 | Arduino Uno R3 | 0 | ◐ |
| 4 | ATtiny | 3 | ⏳ |

### Instruments (4)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | Multimetre | 2 | ⏳ |
| 2 | Güç Kaynağı | 2 | ⏳ |
| 3 | Fonksiyon Üreteci | 2 | ⏳ |
| 4 | Osiloskop | 2 | ⏳ |

### Integrated circuits (6)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | Zamanlayıcı | 2 | ⏳ |
| 2 | Çift Zamanlayıcı | 2 | ⏳ |
| 3 | 741 Operasyonel Yükseltici | 2 | ⏳ |
| 4 | Dörtlü Karşılaştırıcı | 2 | ⏳ |
| 5 | Çift Karşılaştırıcı | 2 | ⏳ |
| 6 | Optokuplör | 2 | ⏳ |

### Power control (12)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | NPN Transistör (BJT) | 2 | ⏳ |
| 2 | PNP Transistör (BJT) | 2 | ⏳ |
| 3 | Küçük Sinyal nMOS Transistör | 2 | ⏳ |
| 4 | Küçük Sinyal pMOS Transistör | 2 | ⏳ |
| 5 | nMOS Transistörü (MOSFET) | 2 | ⏳ |
| 6 | pMOS Transistör (MOSFET) | 2 | ⏳ |
| 7 | TIP120 | 2 | ⏳ |
| 8 | Röle SPDT | 2 | ⏳ |
| 9 | Röle DPDT | 2 | ⏳ |
| 10 | 5 V Regülatör [LM7805] | 2 | ⏳ |
| 11 | 3,3 V Regülatör [LD1117V33] | 2 | ⏳ |
| 12 | H-bridge Motor Sürücüsü | 2 | ⏳ |

### Connectors (2)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | 8 Pinli Header | 1 | ⏳ |
| 2 | USB Standart A | 1 | ⏳ |

### Logic (22)

| No | Component | Stage | State |
|---|---|---|---|
| 1 | Dörtlü NAND Geçidi | 1 | ⏳ |
| 2 | Dörtlü NOR Geçidi | 1 | ⏳ |
| 3 | Dörtlü AND Geçidi | 1 | ⏳ |
| 4 | Dörtlü OR Geçidi | 1 | ⏳ |
| 5 | Dörtlü XOR Geçidi | 1 | ⏳ |
| 6 | On Altılı İnvertör | 1 | ⏳ |
| 7 | Evirici Schmitt Tetikleyici | 1 | ⏳ |
| 8 | Dörtlü NAND Schmitt Tetikleyici | 1 | ⏳ |
| 9 | Üçlü 3 Girişli NAND Geçidi | 1 | ⏳ |
| 10 | Üçlü 3 Girişli AND Geçidi | 1 | ⏳ |
| 11 | Üçlü 3 Girişli NOR Geçidi | 1 | ⏳ |
| 12 | Çift 4 Girişli NAND Geçidi | 1 | ⏳ |
| 13 | Çift 4 Girişli AND Geçidi | 1 | ⏳ |
| 14 | Çift J-K Flip-Flop | 1 | ⏳ |
| 15 | Çift D Flip-Flop | 1 | ⏳ |
| 16 | 4 Bitlik Mandal | 1 | ⏳ |
| 17 | 4 Bit İkili Sayaç | 1 | ⏳ |
| 18 | 4 Bitlik Toplayıcı | 1 | ⏳ |
| 19 | 8 Bit Kaydırma Yazmacı | 1 | ⏳ |
| 20 | Johnson On Yıl Sayacı | 1 | ⏳ |
| 21 | 7 Segmentli Kod Çözücü | 1 | ⏳ |
| 22 | 8 Portlu I2C Genişletici | 1 | ⏳ |

## Starter circuits

### General (10)

| No | Circuit | State |
|---|---|---|
| 1 | LED Yakma | ⏳ |
| 2 | LED Dimmer | ⏳ |
| 3 | LED Anahtarı | ⏳ |
| 4 | Birden Çok LED | ⏳ |
| 5 | RGB LED | ⏳ |
| 6 | DC Motor | ⏳ |
| 7 | Sıcaklık Sensörü | ⏳ |
| 8 | Eğim Sensörü | ⏳ |
| 9 | PIR Sensörü | ⏳ |
| 10 | NPN Transistor | ⏳ |

### Arduino (28)

| No | Circuit | State |
|---|---|---|
| 11 | Breadboard | ⏳ |
| 12 | Yanıp Sönme | ⏳ |
| 13 | Solma | ⏳ |
| 14 | Buton | ⏳ |
| 15 | Dalgalanmaları Kaldır | ⏳ |
| 16 | Durum Değişikliği Algılama | ⏳ |
| 17 | Analog Giriş | ⏳ |
| 18 | Digital Read Serial | ⏳ |
| 19 | Analog Read Serial | ⏳ |
| 20 | Servo | ⏳ |
| 21 | Tone Klavye | ⏳ |
| 22 | Tone Melodi | ⏳ |
| 23 | Tone Çoklu | ⏳ |
| 24 | Ses Perdesi İzleyici | ⏳ |
| 25 | Ultrasonik Aralık Bulucu (3 pin) | ⏳ |
| 26 | Ultrasonik Aralık Bulucu (4 pin) | ⏳ |
| 27 | Neopixel | ⏳ |
| 28 | 2 Kablolu LCD | ⏳ |
| 29 | LCD | ⏳ |
| 30 | Analog Giriş, Seri Çıkış | ⏳ |
| 31 | Kalibrasyon | ⏳ |
| 32 | Yumuşatma | ⏳ |
| 33 | Analog Gerilimi Oku | ⏳ |
| 34 | Gecikmesiz Yanıp Sönme | ⏳ |
| 35 | Giriş Seri Çekme | ⏳ |
| 36 | Nem | ⏳ |
| 37 | Gerilim Ölçer | ⏳ |
| 38 | Infrared Receiver | ⏳ |

### micro:bit (10)

| No | Circuit | State |
|---|---|---|
| 39 | Breadboard | ⏳ |
| 40 | Alarm | ⏳ |
| 41 | Analog | ⏳ |
| 42 | Pusula | ⏳ |
| 43 | Hareketler | ⏳ |
| 44 | Işık | ⏳ |
| 45 | Nem | ⏳ |
| 46 | Radyo | ⏳ |
| 47 | Servo | ⏳ |
| 48 | micro:bit Bağlantı | ⏳ |

### Various (20)

| No | Circuit | State |
|---|---|---|
| 49 | Parlama Devresi Montajı | ⏳ |
| 50 | Devre Montajını Hareket Ettirme | ⏳ |
| 51 | Dönen Devre Montajı | ⏳ |
| 52 | Photodiode | ⏳ |
| 53 | Flex sensor | ⏳ |
| 54 | Force sensor | ⏳ |
| 55 | Small signal nMOS | ⏳ |
| 56 | Small signal pMOS | ⏳ |
| 57 | Large signal pMOSFET | ⏳ |
| 58 | Resistors | ⏳ |
| 59 | Ceramic Capacitor | ⏳ |
| 60 | Polarized Capacitor | ⏳ |
| 61 | DIP Switch DPST | ⏳ |
| 62 | Diode | ⏳ |
| 63 | Zener Diode | ⏳ |
| 64 | Inductor | ⏳ |
| 65 | Phototransistor | ⏳ |
| 66 | Analog gas sensor | ⏳ |
| 67 | DPDT relay | ⏳ |
| 68 | Motion lamp | ⏳ |

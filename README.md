# Half-life-diy-arduboy
Hello everyone, this is my repository for my diy arduboy. Here you'll find the pcb and the 3d models later on.
I have made this DIY arduboy because i like mini handheld game consoles and electronics. This DIY Arduboy is very easy to build and can be made by anyone easily.

Aruduboy is a open source game console made by Kevin Bates. He has opensourced his console and made it easier for anyone to build it and have fun with it. I remember a few years back i tried making it by myself but i failed in doing so because of the technicalities in building it. So i've decided to make this project to let anyone make a DIY Arduboy easily and have fun while doing it.

It was made using KiCad and with the help of the internet. 
I made it in 2 days in the span of 5 hours in the 2 days.

# Features
* 0.96 SPI OLED display
* ISP pins for easy programming
* Buzzer for audio
* Flash chip to store more then 500+ games
* RGB LED
* *Silent* SMD push button switches. Good for long term gaming.

# Instructions
* Flash [Arduboy bootloader](https://github.com/MrBlinky/Arduboy-homemade-package) using the ISP header and a [usb asp](https://robu.in/product/usbasp-avr-programming-device-for-atmel-proccessors/)
* Upload games using the cart builder from MrBlinky [Arduboy-Python-Utilities](https://github.com/MrBlinky/Arduboy-Python-Utilities)
* Start Playing with it!

  - *More detailed instructions will be uploaded later*
# Difference between SMD flash and flash module version
* The main differences between the two version is that in the Flash module version you will be able to easily solder or attach a W25Q128  Flash Storage Module without having to solder the SMD flash chip as it is in the SMD flash module version. 
* The flash module version is easy for soldering as most of the components are through-hole components. Same case for the SMD flash version excluding the SMD flash chip.

# Photos
These are some of the photos of my PCBs.
1) PCB with smd mounted flash chip.
- Front
<img width="3840" height="2186" alt="front without comp diy_ardubo" src="https://github.com/user-attachments/assets/49e19cbd-8b57-48ca-a24d-f84a2984fe2f" />

<details>
  <summary>Click to view front with components</summary>
<img width="3840" height="2186" alt="front with comp diy_ardubo" src="https://github.com/user-attachments/assets/42ee0f89-a05a-497b-9608-034279c71c3d" />

</details>

- Back
<img width="3840" height="2186" alt="back without comp" src="https://github.com/user-attachments/assets/63555ddf-18b8-4b01-b87c-85c6274f4705" />

<details>
  <summary>Click to view back with components</summary>
<img width="3840" height="2186" alt="back with comp" src="https://github.com/user-attachments/assets/38cb664f-a875-4e75-8fa7-b2fd987998b1" />

</details>

* PCB Lay out
<img width="1076" height="602" alt="image" src="https://github.com/user-attachments/assets/8a15bd3b-096f-46a6-b7ca-1f66c445ae82" />

2) PCB with support for flash module.
- Front
<img width="3840" height="2186" alt="without front" src="https://github.com/user-attachments/assets/1940ae99-4988-49f8-be6a-8704443284f2" />

<details>
  <summary>Click to view front with components</summary>
<img width="3840" height="2186" alt="with front" src="https://github.com/user-attachments/assets/3581d7b2-6a37-4bee-a979-b111fc597282" />

</details>

- Back
<img width="3840" height="2186" alt="back without" src="https://github.com/user-attachments/assets/cb29c493-1a43-4b58-ab60-1239877e058d" />

<details>
  <summary>Click to view back with components</summary>
<img width="3840" height="2186" alt="back with" src="https://github.com/user-attachments/assets/ca15ad6a-32ee-4916-8b97-f3e8b4008fec" />

</details>

* PCB Lay out
<img width="1067" height="597" alt="image" src="https://github.com/user-attachments/assets/09214183-a96f-4123-836f-01bd861f99b4" />
  
* Schematics
   - [DIY Arduboy with Flash Module support](https://github.com/Fxplaysz/Half-life-diy-arduboy/blob/main/diy_ardubo_flash_module.pdf)
   - [DIY Arduboy with SMD flash chip](https://github.com/Fxplaysz/Half-life-diy-arduboy/blob/main/diy_arduboy_smd_flash.pdf)

The flash module version supports the addition of a flash module instead of using smd flash chip. Its mainly through hole components making it easier to build and use it.

The SMD version is a little slimmer then the flash module version but its hard to solder without hot air gun. So the choice is yours to build. 

Anyone Interested in building it can check my [BOM list](https://github.com/Fxplaysz/Half-life-diy-arduboy/blob/main/README.md#diy-arduboy--bill-of-materials-flash-module-version). Feel free to ask questions.
Have fun everyone!
# Important information for the BOM
Robu only allows customers to buy items which are ≥₹10 thats the reason some of the items in the BOM have high quantity to reach the limit.

This is the BOM list:

# DIY Arduboy – Bill of Materials (Flash Module Version)

| Part | What it's for | Qty | Unit | Total | Vendor |
| --- | --- | --- | --- | --- | --- |
| [SMD Tactile Switches](https://robu.in/product/1-month-warranty-1138/) | The buttons of my DIY Arduboy | 7 | $0.12 | $0.84 | [Robu.in](https://robu.in/product/1-month-warranty-1138/) |
| [W25Q128 breakout flash chip module](https://zbotic.in/product/w25q128-large-capacity-flash-storage-module/) | The flash chip to hold the games of the flash module version of my DIY Arduboy | 1 | $1.59 | $1.59 | [Zbotic.in](https://zbotic.in/product/w25q128-large-capacity-flash-storage-module/) |
| [USB ASP](https://robu.in/product/usbasp-avr-programming-device-for-atmel-proccessors/) | For programming and flashing the bootloader of the Arduino Pro Micro | 1 | $2.06 | $2.06 | [Robu.in](https://robu.in/product/usbasp-avr-programming-device-for-atmel-proccessors/) |
| [Male header pins](https://robu.in/product/2-54mm-1x40-pin-male-single-row-straight-short-header-strip-pack-of-3/) | To make the pinouts for the battery connector and other connectors | 2 | $0.09 | $0.18 | [Robu.in](https://robu.in/product/2-54mm-1x40-pin-male-single-row-straight-short-header-strip-pack-of-3/) |
| [1k ohm resistor](https://robu.in/product/ntl-mcf-0-25w-1k-through-hole-resistor-1-kohm-mcf-series-250-mw-%c2%b1-5-axial-leaded-250-v/) | To make the CS driver circuit (connecting resistor to BC557) | 5 | $0.02 | $0.10 | [Robu.in](https://robu.in/product/ntl-mcf-0-25w-1k-through-hole-resistor-1-kohm-mcf-series-250-mw-%c2%b1-5-axial-leaded-250-v/) |
| [5V boost module](https://robu.in/product/xl3608-boost-module-5v/) | To boost the voltage of the 3.7V batteries to power up my DIY Arduboy | 1 | $0.52 | $0.52 | [Robu.in](https://robu.in/product/xl3608-boost-module-5v/) |
| [Slide switch](https://robu.in/product/slide-switch-sk-17b/) | Slide switch to turn off or on the DIY Arduboy | 1 | $0.04 | $0.04 | [Robu.in](https://robu.in/product/slide-switch-sk-17b/) |
| [Passive buzzers](https://robu.in/product/1-month-warranty-1248/) | Buzzers to produce sound from my DIY Arduboy | 1 | $0.51 | $0.51 | [Robu.in](https://robu.in/product/1-month-warranty-1248/) |
| [AVR ISP 10 Pin to 6 Pin Adapter Board](https://robu.in/product/avr-isp-10-pin-to-6-pin-adapter-board/) | Adapter for flashing the bootloader and programming | 1 | $0.30 | $0.30 | [Robu.in](https://robu.in/product/avr-isp-10-pin-to-6-pin-adapter-board/) |
| [24AWG Single core teflon wire](https://robu.in/product/24awg-single-core-teflon-wire-red/) | For connecting passive components like the battery with the booster | 3 | $0.14 | $0.42 | [Robu.in](https://robu.in/product/24awg-single-core-teflon-wire-red/) |
| [DiyArduboyFlashModule](https://robu-prod-media.s3.ap-south-1.amazonaws.com/PCB/pcb_6aca6de32484f_gerber_file.zip) | Flash module PCB version of my DIY Arduboy (no SMD flash soldering needed) | 5 | $1.86 | $9.30 | [Robu.in](https://robu-prod-media.s3.ap-south-1.amazonaws.com/PCB/pcb_6aca6de32484f_gerber_file.zip) |
| [0.96 OLED Display Module](https://robu.in/product/0-96-oled-display-module-spi-i2c-128x64-7-pin-blue/) | The main display of my DIY Arduboy. It will display the games | 1 | $2.47 | $2.47 | [Robu.in](https://robu.in/product/0-96-oled-display-module-spi-i2c-128x64-7-pin-blue/) |
| [10k resistor](https://robu.in/product/mfr-25frf52-10k-yageo-metal-film-resistors-10k%cf%89-250mw-%c2%b1100ppm-%e2%84%83-%c2%b11-plugind2-4xl6-3mm-through-hole-resistors-rohs/) | To protect the CS pin from 5V voltage | 5 | $0.03 | $0.15 | [Robu.in](https://robu.in/product/mfr-25frf52-10k-yageo-metal-film-resistors-10k%cf%89-250mw-%c2%b1100ppm-%e2%84%83-%c2%b11-plugind2-4xl6-3mm-through-hole-resistors-rohs/) |
| [BC557 Transistor](https://robu.in/product/bc557range420-800-jiangsu-changjing-electronics-technology-co-ltd-50v-625mw-4202ma5v-100ma-pnp-to-92-3-bipolar-bjt-rohs/) | To build the CS driver of my DIY Arduboy | 4 | $0.03 | $0.12 | [Robu.in](https://robu.in/product/bc557range420-800-jiangsu-changjing-electronics-technology-co-ltd-50v-625mw-4202ma5v-100ma-pnp-to-92-3-bipolar-bjt-rohs/) |
| [100nF capacitor](https://robu.in/product/100nf-50v-disc-capacitor/) | To smooth out and protect the flash chip from voltage spikes | 10 | $0.01 | $0.10 | [Robu.in](https://robu.in/product/100nf-50v-disc-capacitor/) |
| [RGB SMD LED](https://robu.in/product/1-month-warranty-186/) | To display color lights for my DIY Arduboy | 2 | $0.05 | $0.10 | [Robu.in](https://robu.in/product/1-month-warranty-186/) |
| [Arduino Pro Micro](https://robu.in/product/pro-micro-type-c-microcontroller-development-board-for-arduino/) | Main microcontroller responsible for running my DIY Arduboy | 1 | $5.57 | $5.57 | [Robu.in](https://robu.in/product/pro-micro-type-c-microcontroller-development-board-for-arduino/) |
| [LiPo Battery](https://robu.in/product/nova-103450-2000mah-3-7v-lipo-battery-pack/) | Battery for the DIY Arduboy board | 1 | $3.55 | $3.55 | [Robu.in](https://robu.in/product/nova-103450-2000mah-3-7v-lipo-battery-pack/) |
| [Female header pin](https://robu.in/product/fh2-54-09-10pzd-xunpu-plugin1x10-pin-2-54mm-female-headers-rohs/) | To connect the OLED display and Arduino Pro Micro with the components | 1 | $0.20 | $0.20 | [Robu.in](https://robu.in/product/fh2-54-09-10pzd-xunpu-plugin1x10-pin-2-54mm-female-headers-rohs/) |
| [TP4056](https://robu.in/product/tp4056-1a-li-ion-lithium-battery-charging-module-with-current-protection-type-c/) | Battery charging for the DIY Arduboy board | 1 | $0.20 | $0.20 | [Robu.in](https://robu.in/product/tp4056-1a-li-ion-lithium-battery-charging-module-with-current-protection-type-c/) |
| **Parts subtotal** | — | — | — | **$28.32** | — |
| **Tax & shipping** | For the whole order | — | — | **$2.24** | — |
| **Total** | — | — | — | **$30.56** | — |



# DIY Arduboy – Bill of Materials (SMD Flash Version)

| Part | What it's for | Qty | Unit | Total | Vendor |
| --- | --- | --- | --- | --- | --- |
| [SMD Tactile Switches](https://robu.in/product/1-month-warranty-1138/) | The buttons of my DIY Arduboy | 7 | $0.12 | $0.84 | [Robu.in](https://robu.in/product/1-month-warranty-1138/) |
| [W25Q128JVSIQ SMD Flash Chip (SOIC-8)](https://robu.in/product/w25q128jvsiq-winbond-electronics-serial-nor-flash-memory-dual-quad-spi-3v-128mbit-133mhz-8pin-soic/) | The 16MB SMD flash chip to hold games on the SMD version of my DIY Arduboy | 1 | $3.31 | $3.31 | [Robu.in](https://robu.in/product/w25q128jvsiq-winbond-electronics-serial-nor-flash-memory-dual-quad-spi-3v-128mbit-133mhz-8pin-soic/) |
| [USB ASP](https://robu.in/product/usbasp-avr-programming-device-for-atmel-proccessors/) | For programming and flashing the bootloader of the Arduino Pro Micro | 1 | $2.06 | $2.06 | [Robu.in](https://robu.in/product/usbasp-avr-programming-device-for-atmel-proccessors/) |
| [Male header pins](https://robu.in/product/2-54mm-1x40-pin-male-single-row-straight-short-header-strip-pack-of-3/) | To make the pinouts for the battery connector and other connectors | 2 | $0.09 | $0.18 | [Robu.in](https://robu.in/product/2-54mm-1x40-pin-male-single-row-straight-short-header-strip-pack-of-3/) |
| [1k ohm resistor](https://robu.in/product/ntl-mcf-0-25w-1k-through-hole-resistor-1-kohm-mcf-series-250-mw-%c2%b1-5-axial-leaded-250-v/) | To make the CS driver circuit (connecting resistor to BC557) | 5 | $0.02 | $0.10 | [Robu.in](https://robu.in/product/ntl-mcf-0-25w-1k-through-hole-resistor-1-kohm-mcf-series-250-mw-%c2%b1-5-axial-leaded-250-v/) |
| [5V boost module](https://robu.in/product/xl3608-boost-module-5v/) | To boost the voltage of the 3.7V batteries to power up my DIY Arduboy | 1 | $0.52 | $0.52 | [Robu.in](https://robu.in/product/xl3608-boost-module-5v/) |
| [Slide switch](https://robu.in/product/slide-switch-sk-17b/) | Slide switch to turn off or on the DIY Arduboy | 1 | $0.04 | $0.04 | [Robu.in](https://robu.in/product/slide-switch-sk-17b/) |
| [Passive buzzers](https://robu.in/product/1-month-warranty-1248/) | Buzzers to produce sound from my DIY Arduboy | 1 | $0.51 | $0.51 | [Robu.in](https://robu.in/product/1-month-warranty-1248/) |
| [AVR ISP 10 Pin to 6 Pin Adapter Board](https://robu.in/product/avr-isp-10-pin-to-6-pin-adapter-board/) | Adapter for flashing the bootloader and programming | 1 | $0.30 | $0.30 | [Robu.in](https://robu.in/product/avr-isp-10-pin-to-6-pin-adapter-board/) |
| [24AWG Single core teflon wire](https://robu.in/product/24awg-single-core-teflon-wire-red/) | For connecting passive components like the battery with the booster | 3 | $0.14 | $0.42 | [Robu.in](https://robu.in/product/24awg-single-core-teflon-wire-red/) |
| [ArduboyFlashChipSMD](https://robu-prod-media.s3.ap-south-1.amazonaws.com/PCB/pcb_6aca6d7ae1b39_gerber_file.zip) | SMD PCB version of my DIY Arduboy | 5 | $1.86 | $9.30 | [Robu.in](https://robu-prod-media.s3.ap-south-1.amazonaws.com/PCB/pcb_6aca6d7ae1b39_gerber_file.zip) |
| [0.96 OLED Display Module](https://robu.in/product/0-96-oled-display-module-spi-i2c-128x64-7-pin-blue/) | The main display of my DIY Arduboy. It will display the games | 1 | $2.47 | $2.47 | [Robu.in](https://robu.in/product/0-96-oled-display-module-spi-i2c-128x64-7-pin-blue/) |
| [10k resistor](https://robu.in/product/mfr-25frf52-10k-yageo-metal-film-resistors-10k%cf%89-250mw-%c2%b1100ppm-%e2%84%83-%c2%b11-plugind2-4xl6-3mm-through-hole-resistors-rohs/) | To protect the CS pin from 5V voltage | 5 | $0.03 | $0.15 | [Robu.in](https://robu.in/product/mfr-25frf52-10k-yageo-metal-film-resistors-10k%cf%89-250mw-%c2%b1100ppm-%e2%84%83-%c2%b11-plugind2-4xl6-3mm-through-hole-resistors-rohs/) |
| [BC557 Transistor](https://robu.in/product/bc557range420-800-jiangsu-changjing-electronics-technology-co-ltd-50v-625mw-4202ma5v-100ma-pnp-to-92-3-bipolar-bjt-rohs/) | To build the CS driver of my DIY Arduboy | 4 | $0.03 | $0.12 | [Robu.in](https://robu.in/product/bc557range420-800-jiangsu-changjing-electronics-technology-co-ltd-50v-625mw-4202ma5v-100ma-pnp-to-92-3-bipolar-bjt-rohs/) |
| [100nF capacitor](https://robu.in/product/100nf-50v-disc-capacitor/) | To smooth out and protect the flash chip from voltage spikes | 10 | $0.01 | $0.10 | [Robu.in](https://robu.in/product/100nf-50v-disc-capacitor/) |
| [RGB SMD LED](https://robu.in/product/1-month-warranty-186/) | To display color lights for my DIY Arduboy | 2 | $0.05 | $0.10 | [Robu.in](https://robu.in/product/1-month-warranty-186/) |
| [Arduino Pro Micro](https://robu.in/product/pro-micro-type-c-microcontroller-development-board-for-arduino/) | Main microcontroller responsible for running my DIY Arduboy | 1 | $5.57 | $5.57 | [Robu.in](https://robu.in/product/pro-micro-type-c-microcontroller-development-board-for-arduino/) |
| [LiPo Battery](https://robu.in/product/nova-103450-2000mah-3-7v-lipo-battery-pack/) | Battery for the DIY Arduboy board | 1 | $3.55 | $3.55 | [Robu.in](https://robu.in/product/nova-103450-2000mah-3-7v-lipo-battery-pack/) |
| [Female header pin](https://robu.in/product/fh2-54-09-10pzd-xunpu-plugin1x10-pin-2-54mm-female-headers-rohs/) | To connect the OLED display and Arduino Pro Micro with the components | 1 | $0.20 | $0.20 | [Robu.in](https://robu.in/product/fh2-54-09-10pzd-xunpu-plugin1x10-pin-2-54mm-female-headers-rohs/) |
| [TP4056](https://robu.in/product/tp4056-1a-li-ion-lithium-battery-charging-module-with-current-protection-type-c/) | Battery charging for the DIY Arduboy board | 1 | $0.20 | $0.20 | [Robu.in](https://robu.in/product/tp4056-1a-li-ion-lithium-battery-charging-module-with-current-protection-type-c/) |
| **Parts subtotal** | — | — | — | **$30.04** | — |
| **Tax & shipping** | For the whole order | — | — | **$1.70** | — |
| **Total** | — | — | — | **$31.74** | — |
# 

**Firmware Credit:** The test firmware used for this project is [Back to the Jungle](https://github.com/eried/ArduboyBackToTheJungle) created by **eried**.

* **Arduboy community:** https://community.arduboy.com/

* **Arduboy:** https://www.arduboy.com/

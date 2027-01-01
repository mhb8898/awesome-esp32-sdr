# Awesome ESP32 SDR [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of ESP32 software-defined radio (SDR) projects: raw I/Q capture with ESP-SDR, spectrum analyzers, satellite, drone and 433 MHz receivers, Wi-Fi CSI sensing, and packet sniffers.

An ESP32 is sold as a Wi-Fi and Bluetooth chip. In 2026 several people found a hidden path inside it that hands the raw radio signal to software. That turns a board costing a few dollars into an SDR receiver that can show, record and decode much more than Wi-Fi. This list collects the best work built on that, for the ESP32, ESP32-S3, ESP32-C3, ESP32-C5, ESP32-C6 and newer chips, plus projects that pair an ESP32 with a separate radio chip or an RTL-SDR.

## How to read this list

Every project's own README was read before it was added. **Nothing here was run by the list's authors**, so the mark describes the evidence each project publishes, not our own tests.

| Mark | Meaning |
|---|---|
| ✅ | Publishes results from real hardware or real signals |
| 🟡 | Partly shown: some features are untested, or the result is preliminary |
| ⚪ | Describes what it does, but we found no test results in its README |
| 📡 | Can also transmit. That may need a licence or a shielded lab where you live |

**Words used here**

- **I/Q samples**: the raw radio signal as numbers. With these, software can decode almost anything the radio can hear.
- **Snapshot**: a very short recording, about a millisecond, then a gap. Good for seeing what is there, bad for listening.
- **Gap-free**: non-stop recording, needed for voice and most decoding.
- **kS/s, MS/s**: thousand or million samples per second. Roughly, how wide a slice of radio you get at once.

## Contents

- [Which one should I try first?](#which-one-should-i-try-first)
- [Receivers using the ESP32's own radio](#receivers-using-the-esp32s-own-radio)
- [Use it with desktop, phone and browser SDR apps](#use-it-with-desktop-phone-and-browser-sdr-apps)
- [Satellites and navigation](#satellites-and-navigation)
- [Drones, remote controls and FPV video](#drones-remote-controls-and-fpv-video)
- [Phone network signals](#phone-network-signals)
- [Spectrum analysers and signal finders](#spectrum-analysers-and-signal-finders)
- [Wi-Fi sensing](#wi-fi-sensing)
- [Packet sniffers and open radio drivers](#packet-sniffers-and-open-radio-drivers)
- [Projects that also transmit](#projects-that-also-transmit)
- [ESP32 plus a separate radio chip](#esp32-plus-a-separate-radio-chip)
- [Related, but not an ESP32](#related-but-not-an-esp32)

## Which one should I try first?

| You have | Start with | Why |
|---|---|---|
| Almost any ESP32 | [esp-sdr](https://github.com/ESPARGOS/esp-sdr) | Installs and runs from a browser |
| Original ESP32 | [esp32-d8rx](https://github.com/mb6611/esp32-d8rx) | Gap-free, and its host tools run on a Mac |
| ESP32-C3 | [ESPReceiver](https://github.com/sozden/ESPReceiver) | Click a signal and listen; says honestly what it can hear (Windows) |
| ESP32-C6 | [esp32-multiband-sdr](https://github.com/kbeckmann/esp32-multiband-sdr) | Gap-free, and hears 433 MHz |
| ESP32-S3 | [sdrpp-esp-sdr-source](https://github.com/z2labs/sdrpp-esp-sdr-source) | Works directly in SDR++, with lab measurements |
| ESP32-C5 | [esp32c5-spectrum](https://github.com/jamesjulier/esp32c5-spectrum) | Shows both 2.4 and 5 GHz |
| ESP32-S31 | [SoapyESPSDR](https://github.com/ESPARGOS/SoapyESPSDR) | The widest gap-free stream to ordinary SDR apps |

## Receivers using the ESP32's own radio

No extra radio hardware, unless noted.

- ✅ [esp-sdr](https://github.com/ESPARGOS/esp-sdr) - The base most of this list builds on. Snapshots at up to 80 MS/s, and gap-free I/Q on the S3 and S31. *Chips: ESP32, C2, C3, C5, C6, C61, H2, S2, S3, S31.*
- ✅ [esp32-multiband-sdr](https://github.com/kbeckmann/esp32-multiband-sdr) - Gap-free 100 kS/s far outside the Wi-Fi band. Reception is verified at 433 and 446 MHz, in parts of 1800-2934 MHz and near 5.2 GHz; the other ranges it can tune are marked unverified. DMR, Wi-Fi and Bluetooth LE were decoded off the air; APRS, POCSAG and ADS-B only from synthetic signals. The author says it will not be maintained. *Chip: C6.*
- ✅ [esp32-d8rx](https://github.com/mb6611/esp32-d8rx) - Makes the original ESP32 gap-free: 31.25 kS/s at 8 bits, or 250 kS/s at 1 bit. Follows a FrSky D8 remote control across all 47 channels and decoded 97.7% of hop slots in a published run. Includes an `rtl_tcp` bridge for SDR++ and gqrx. *Chip: ESP32.*
- ✅ [ESPReceiver](https://github.com/sozden/ESPReceiver) - Sweep the spectrum, click a signal and listen, on a Windows PC. Reception was confirmed at points between 367 and 3273 MHz, with a published sensitivity table: good near 2.3 GHz, but below 1 GHz it hears only strong or nearby signals. Tested on one board. *Chip: C3.*
- ✅ 📡 [espiq](https://github.com/Andste82/espiq) - One tool and protocol for four chips, with a SoapySDR driver. Streams without gaps at up to 400 kS/s on the C6, 417 kS/s on the C5, 333 kS/s on the original ESP32 and 20 MS/s on the S31. Early, but tested against a HackRF. *Chips: ESP32, C5, C6, S31.*
- ✅ 📡 [esp32s3-radio-exploration](https://github.com/szajsjem/esp32s3-radio-exploration) - Lab report mapping the S3's hidden radio controls, with code. Shows 433 MHz, 868 MHz and 5 GHz reception from nearby transmitters, using an antenna made for each band. Read `findings.md`, which is newer than the README. *Chip: S3.*
- ✅ [eSpDR](https://github.com/h0m3us3r/eSpDR) - The full 80 MS/s without gaps, by adding an FPGA board and a USB 3 adapter. Its document on how the radio works inside is worth reading by itself. *Chip: S3 plus FPGA.*
- ✅ [FF-ESP-SDR](https://github.com/bootdsc/FF-ESP-SDR) - 40 MS/s without lost blocks, by pairing two cheap boards: a C5 receives and a P4 sends the samples over fast USB. Works with SDR++. *Chips: C5 plus P4.*
- ✅ [espsoup-p4-bridge](https://github.com/pit711/espsoup-p4-bridge) - Turns the C6 inside a Waveshare ESP32-P4 module into a receiver you reach over Ethernet. *Chips: C6 plus P4.*
- ✅ 📡 [zsdr](https://github.com/cyber-murmel/zsdr) - One code base for many boards, with a table of measured sample rates. **Its README warns that the image may permanently alter the radio's analog characteristics**, so use a board you can spare. *Chips: ESP32, C5, C6, S3, S31.*
- ✅ 📡 [esp32-sdr-rs](https://github.com/offlabelsilicon/esp32-sdr-rs) - Bare-metal Rust framework with many decoders. On an original ESP32 it received 938 valid DECT cordless phone beacons in 15 seconds. *Chips: S3, ESP32 (receive only).*
- ⚪ [CardputerADV-SDR](https://github.com/fedaykinofdune/CardputerADV-SDR) - Pocket receiver with screen, keyboard and speaker. Listens to FM, AM and Morse without a computer. *Boards: M5Stack Cardputer ADV, LilyGO T-Dongle S3.*
- 🟡 [efir-esp32-s3-sdr-receiver](https://github.com/roman885-85/efir-esp32-s3-sdr-receiver) - Touchscreen receiver with waterfall, listening and decoders for Bluetooth LE, Zigbee, LoRa and nRF24. Some decoders have not been tried on real devices. In English and Ukrainian. *Board: ES3C28P (S3).*

## Use it with desktop, phone and browser SDR apps

- ✅ [sdrpp-esp-sdr-source](https://github.com/z2labs/sdrpp-esp-sdr-source) - Adds the S3 to SDR++ directly, gap-free at up to 250 kS/s. Includes a lab comparison with a HackRF One. *Chip: S3.*
- ✅ [esp-sdr-bridge](https://github.com/z2labs/esp-sdr-bridge) - Serves the S3's signal to SDR++, SDR#, GNU Radio and gqrx, also over a network. *Chip: S3.*
- 🟡 [SoapyESPSDR](https://github.com/ESPARGOS/SoapyESPSDR) - Plugin for gqrx, GNU Radio and other SoapySDR apps. Up to 20 MS/s over USB or 40 MS/s over Ethernet; esp-sdr calls this firmware experimental. *Chip: S31.*
- ⚪ [esp-web-sdr](https://github.com/ESPARGOS/esp-web-sdr) - The browser viewer and installer for esp-sdr. Also works in Chrome on Android for boards with native USB.
- ⚪ [sdr](https://github.com/hotwire-lab/sdr) - Another browser viewer, scanner and installer, with a demo mode that needs no board. *Boards: XIAO ESP32-S3 and ESP32-C6.*

## Satellites and navigation

- ✅ [esp32-space-observatory](https://github.com/Keven-Crick/esp32-space-observatory) - Hears Starlink Direct to Cell satellites with a small antenna at a window, in countries where a phone operator offers that service. Receive only, by policy. *Chips: C6, S3.*
- 🟡 [snappnt](https://github.com/h-shiono/snappnt) - Looks for India's NavIC navigation satellites at 2492 MHz. An ESP32-C5 picked up one satellite in a preliminary test, **behind a 45 cm dish**. *Chips: C3 (cable test), C5 (sky test).*
- 🟡 [SatHunter-SDR](https://github.com/z2labs/SatHunter-SDR) - Android app that finds a satellite, points you at it and follows its frequency. Field-tested with an RTL-SDR; its table still lists satellite reception with an ESP32 as to do. *Chips: S3, S31, C5, C6.*
- 🟡 [SatHunter-WEB-SDR](https://github.com/z2labs/SatHunter-WEB-SDR) - The browser version, made for classrooms. Can simulate a pass without hardware. *Chip: S3.*

## Drones, remote controls and FPV video

- ✅ [esp32-drone-detector](https://github.com/dougofredo/esp32-drone-detector) - Detects DJI video links and Remote ID at 2.4 GHz. Tested live with one DJI Mini 3. *Chip: ESP32.*
- ✅ [ESP32-DroneID](https://github.com/esevenboy/ESP32-DroneID) - Decodes DJI DroneID on the chip. Newer O4 drones encrypt most of the message. *Chips: C5, S3.*
- ✅ [widscan58](https://github.com/CapnBry/widscan58) - Shows which 5.8 GHz video channels are in use, and can time race laps. *Chip: C5.*
- 🟡 [C5VRX](https://github.com/Twotoz/C5VRX) - Turns analog 5.8 GHz FPV video into a picture, with a few resistors as the video output. Experimental; the author warns against relying on it to fly. *Chip: C5.*
- 🟡 [FPVGateC5MK](https://github.com/LouisHitchcock/FPVGateC5MK) - Times up to eight drone racers at once from one board. Lap accuracy has not been checked against video yet. *Chip: C5.*

## Phone network signals

These read only the public signals that every cell sends to all phones.

- ✅ [tower-hunter](https://github.com/jcpsimmons/tower-hunter) - Handheld meter that finds 4G cells and shows their ID and strength. It picked up three carriers at a window. The author notes that the chip may transmit briefly while calibrating. *Chip: C6.*
- ⚪ [NoModem-ETWS](https://github.com/mah-jp/NoModem-ETWS) - Watches for Japan's earthquake and tsunami alerts on 4G and sounds a buzzer. Do not rely on it for safety. *Chip: S3.*
- 🟡 [Piranesi-SDR-Suite](https://github.com/P1R4N351/Piranesi-SDR-Suite) - A large set of receive-only decoders in one firmware, including 2G, 3G, 4G, Bluetooth LE and Zigbee. Has on-device results, but its separate 2G project decoded no live cell. *Chip: S3.*

## Spectrum analysers and signal finders

- ⚪ [esp32c5-spectrum](https://github.com/jamesjulier/esp32c5-spectrum) - 2.4 and 5 GHz display that works alone or in a browser. Good for finding what disturbs your Wi-Fi. *Chip: C5.*
- ⚪ [ESP-WiFi-Jam-Detector](https://github.com/TheDigital1/ESP-WiFi-Jam-Detector) - Learns what normal looks like and warns when it changes. It cannot tell a jammer from a microwave oven. *Board: Waveshare ESP32-C5-Touch-LCD-3.5.*
- ⚪ [Funkpetze](https://github.com/NikolaiRadke/Funkpetze) - Answers "does this gadget transmit, and where is it?". Covers cordless phones, Bluetooth trackers and Wi-Fi. *Board: Oxocard Connect (ESP32).*
- ⚪ [esp-sdr-lilka](https://github.com/dieron/esp-sdr-lilka) - Pocket spectrum display. *Board: Lilka v2 (S3).*
- 🟡 [esp-sdr-cyd-c5](https://github.com/dieron/esp-sdr-cyd-c5) - Touchscreen analyser for both Wi-Fi bands, with views for Wi-Fi channels, FPV video and radar pulses. The video and radar views were tested with simulated signals only. *Board: RockBase NM-CYD-C5 (C5).*
- ⚪ [esp32c5-rf-gadget](https://github.com/Atul-8/esp32c5-rf-gadget) - Desk gadget with a round screen that sweeps both Wi-Fi bands. *Board: XIAO ESP32-C5.*
- ⚪ [ESP32_C5_Wifi_spectrum_analyzer](https://github.com/ji10me/ESP32_C5_Wifi_spectrum_analyzer) - Python desktop app for the standard esp-sdr firmware. Documented in English and Japanese. *Chip: C5.*

## Wi-Fi sensing

These use channel state information (CSI): how a room changes a Wi-Fi signal on its way to you.

- ✅ [ESPectre](https://github.com/francescopace/espectre) - Motion sensor for Home Assistant and Matter. Publishes its tests and failed experiments, and says plainly that it cannot count or identify people. *Chips: ESP32, C3, C5, C6, S2, S3.*
- ⚪ [esp-csi](https://github.com/espressif/esp-csi) - Espressif's official examples and background reading.
- ⚪ [ESP32-CSI-Tool](https://github.com/StevenMHernandez/ESP32-CSI-Tool) - A long-standing tool for collecting CSI. Needs the old ESP-IDF 4.3; last updated in 2024. *Chip: ESP32.*
- ⚪ [CSIKit](https://github.com/Gi-z/CSIKit) - Python tools to read and plot CSI recordings from ESP32 and other Wi-Fi cards.
- ⚪ [esp-ppb](https://github.com/jonathanmuller/esp-ppb) - Keeps several battery-powered boards in step over the air, so they can work out where a signal comes from. *Chip: C3 with custom hardware.*
- ⚪ 📡 [pyespargos](https://github.com/ESPARGOS/pyespargos) - Software for ESPARGOS One, an array of eight ESP32 radios that shows the direction of Wi-Fi and Bluetooth signals. *Needs the ESPARGOS One hardware.*

## Packet sniffers and open radio drivers

- ✅ [esp32c6-sniffer](https://github.com/Thenewmanator15/esp32c6-sniffer) - Sends Zigbee/Thread, Wi-Fi or Bluetooth LE packets to Wireshark, one type at a time. Passive only. *Board: XIAO ESP32-C6.*
- ⚪ [esp32c5-wireshark-sniffer](https://github.com/oshri-almog/esp32c5-wireshark-sniffer) - Several boards at once, on 2.4 and 5 GHz, with channel controls inside Wireshark. *Chip: C5.*
- ⚪ 📡 [esp32_bluetooth_classic_sniffer](https://github.com/Matheus-Garbelini/esp32_bluetooth_classic_sniffer) - Looks inside Bluetooth Classic connections. It is active: it connects to the device and can inject packets, so use it only on your own. Last updated in 2023. *Chip: ESP32.*
- 🟡 📡 [esp32-open-mac](https://github.com/esp32-open-mac/esp32-open-mac) - Reverse-engineered open Wi-Fi driver. Sends and receives, but still needs Espressif's code to start the radio. *Chip: ESP32.*
- ✅ 📡 [esp32c6-open-mac](https://github.com/okhsunrog/esp32c6-open-mac) - Lab notebook on the C6's undocumented Wi-Fi hardware. About transmitting, but useful for its notes on the chip. *Chip: C6.*
- ✅ 📡 [esp-open-radio](https://github.com/simantic-dev/esp-open-radio) - Open Bluetooth LE controller with a detailed map of the radio's registers. *Chips: C3, S3, C5, C6; S31 as an experiment.*

## Projects that also transmit

Listed because they show how far the radio can go. Read your local rules first.

- ✅ 📡 [esp32-sdr-trx](https://github.com/jochenhammes/esp32-sdr-trx) - Gap-free receiver for SDR++, plus voice transmission for licensed amateurs. On an original ESP32 it loads into memory and leaves the stored program alone. Tested on Linux only. *Chips: S3, ESP32 (narrow receive), C3 (transmit only).*
- 🟡 📡 [ESP32-RTX-SA](https://github.com/barisdinc/ESP32-RTX-SA) - Turns esp32-sdr-trx into a stand-alone amateur radio with a screen and knob. Of its receive modes, only upper sideband was checked on the air. *Chip: S3.*
- 🟡 📡 [NoModem](https://github.com/jonathanmuller/NoModem) - Makes the chip a 4G phone, and partly 5G. Its table shows what works with real equipment. The default firmware only receives. *Chip: S3.*
- ✅ 📡 [newmodem](https://github.com/HeroesLament/newmodem) - A 5G phone in Rust. Connected to one test network inside a shielded box. *Chip: S3.*
- ✅ 📡 [ChipCell](https://github.com/whstudio123/ChipCell) - A tiny 4G base station that served a web page to two real phones. **Starts transmitting at power-up; shielded labs only.** *Chip: S31.*
- ✅ 📡 [Wilo-lora-interop](https://github.com/davidbuzz/Wilo-lora-interop) - Sends and receives 2.4 GHz LoRa without a LoRa chip, and links to an unmodified RadioMaster remote. *Chip: S3.*
- 🟡 📡 [voyager-at-home](https://github.com/Trel725/voyager-at-home) - A very slow link for very weak signals, with a good explanation. Tested with one pair of boards, 1.5 m apart. *Chips: S3 (sender), Raspberry Pi Pico 2 W (receiver).*
- ✅ 📡 [esp32-sdr](https://github.com/chrismoos/esp32-sdr) - Two boards wired together so one sends while the other receives, for SoapySDR apps. *Chip: S3 (two boards).*
- 🟡 📡 [esphazigbeegw](https://github.com/ConorShore/esphazigbeegw) - Zigbee gateway for Home Assistant on a chip that has no Zigbee radio. Proof of concept; ran overnight with two devices. *Chip: S3.*
- ✅ 📡 [ESP-AnalogRadio](https://github.com/kaboom748/ESP-AnalogRadio) - Stereo FM, AM and single sideband between two cheap boards, controlled from a browser. *Chips: ESP8266, ESP32, C5, C6, S3.*

## ESP32 plus a separate radio chip

Here another chip or USB receiver does the listening and the ESP32 does the thinking. This is the practical route to bands the ESP32's own radio cannot hear.

- ✅ [OrcSDR](https://github.com/hardcoreerik/OrcSDR) - Touchscreen SDR for aircraft, shortwave, FM and more, without a computer. *Needs an M5Stack Tab5 (P4) and an RTL-SDR.*
- ✅ [esp32-p4-rtl-sdr](https://github.com/John-ODell/esp32-p4-rtl-sdr) - Handheld spectrum display and aircraft map. *Needs a Waveshare P4 kit and an RTL-SDR Blog V4.*
- 🟡 [esp32-s3-sdr](https://github.com/melihkarakelle/esp32-s3-sdr) - Web receiver that also decodes Meteor-M2 weather satellite pictures. Tested with recordings, not yet with a real pass. *Needs an S3 and an RTL-SDR.*
- 🟡 [rf-scope-p4-c5](https://github.com/thefatmoop/rf-scope-p4-c5) - Touchscreen spectrum display and decoders, with an optional ESP32-C5 for 2.4 and 5.8 GHz. *Needs a Waveshare P4 board and an RTL-SDR.*
- 🟡 [sdr-fox-node](https://github.com/SondeFox/sdr-fox-node) - Turns a LoRa board into a wireless receiver for weather balloon apps. No real balloon received yet. *Needs an SX1276 or LR2021 board.*
- ⚪ 📡 [LakeShark](https://github.com/SAMS0N1TE/LakeShark) - Handheld scanner for digital voice, pagers, ships, aircraft and weather balloons. *Needs a P4 board with an SX1262, LR2021 or RTL-SDR.*
- ✅ [esp32-sdr-meter](https://github.com/kedube/esp32-sdr-meter) - Reads water, gas and electricity meters into Home Assistant. Tested with common North American types; European meters are an untested beta. *Needs an S31 board and an Airspy Mini.*
- ✅ [rtl_433_ESP](https://github.com/NorthernMan54/rtl_433_ESP) - Decodes many 433 MHz weather sensors and remotes. The author gets about half the range of an RTL-SDR, or less. *Needs an ESP32 with CC1101 or SX127x.*
- ✅ [Stratos](https://github.com/SensorsIot/Stratos) - Tracks weather balloons. Verified with a real Vaisala RS41; other types are not confirmed. *Needs a LILYGO T3 V1.6.*
- ⚪ [BresserWeatherSensorReceiver](https://github.com/matthias-bs/BresserWeatherSensorReceiver) - Reads Bresser weather stations at 868 MHz. *Needs CC1101, SX1276, SX1262 or LR1121.*
- ⚪ [esp32_cc1101_wmbus](https://github.com/alex-icesoft/esp32_cc1101_wmbus) - Reads European wireless M-Bus utility meters. No licence file. *Needs a CC1101.*
- 🟡 [LoraSA](https://github.com/Genaker/LoraSA) - Spectrum display using a LoRa board. Several listed boards are marked untested. *Needs an ESP32 LoRa board.*
- ⚪ [Fennec](https://github.com/cifertech/Fennec) - Handheld shortwave, AM and FM receiver that decodes pictures (SSTV) and Morse. *Needs an S3 and an SI4732.*
- ⚪ [ESP32_SDR_GPS](https://github.com/iliasam/ESP32_SDR_GPS) - A GPS receiver where the ESP32 does all the signal processing. Has a demo video. *Needs a MAX2769.*
- ✅ [ESP32-SDR](https://github.com/radioroy/ESP32-SDR) - Shortwave receiver. Includes a recording of two distant receivers combined into stereo. No licence file; last updated in 2022.

## Related, but not an ESP32

- ✅ [pi5-wifi-sdr](https://github.com/TheOddSock/pi5-wifi-sdr) - The same idea on a Raspberry Pi 5's Wi-Fi chip: an hour of gap-free reception at 833 kS/s.

## Listening responsibly

What you may receive, decode or share differs by country. Receiving public broadcasts is usually treated differently from reading private messages. Check your local rules, and only inspect devices and networks you own or may test.

## Contributing

Suggestions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

The list is free to reuse under [CC0 1.0](LICENSE). Linked projects have their own licences.

*Last checked: 1 January 2027.*

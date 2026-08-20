# Pocket AI Voice Assistant

A tiny companion from the future that lives on your desk.

BIPS is not just a gadget — it's a little friend you actually want to talk to. It reminds you to take a break, drink water, and step away from the screen. You speak, it responds. It searches the internet, remembers facts, and shows its mood on a tiny OLED screen. Put it on your desk and watch colleagues stop by, touch it, ask questions, and smile.

No subscriptions. No token limits. No "upgrade to premium" popups. Connects to Wi-Fi once and forgets about it. Remembers up to 10 networks, so you can take it outside on a mobile hotspot. Choose a voice, set a personality — make it yours.

The semi-transparent case is not just for looks. It's a statement: this is what AI looks like when it becomes something you can hold, turn around, and see how it works inside.

![Pocket AI Voice Assistant](assets/hero-ai-assistant.png)

---

## What Is This

A fully functional AI voice assistant you can carry in your pocket. Built on the ESP32-S3 microcontroller with [Xiaozhi](https://github.com/78/xiaozhi-esp32) open-source firmware, it connects to Wi-Fi, listens to your voice, processes speech in the cloud, and responds through a tiny speaker.

The OLED screen shows "Listening..." when you speak, Wi-Fi status, and conversation state. It's a real, working AI companion — smaller than a matchbox.

**Dimensions:** 45 x 30 x 16 mm

## Components

| Component | Purpose |
|-----------|---------|
| **ESP32-S3 module** | Dual-core Xtensa LX7, 240MHz, Wi-Fi + BLE |
| **OLED 0.96" (SSD1306)** | Status display, I2C (0x3C) |
| **Microphone** | Voice input |
| **Compact speaker** | Audio output |
| **Li-Po 400mAh (LSA 602530)** | 3.7V rechargeable battery |
| **USB-C charging module** | Modern charging connector |
| **PCB Wi-Fi antenna** | Flexible printed antenna for better range |
| **Power switch** | On/off toggle |
| **Transparent plastic case** | Shows the engineering inside |

## How It Works

1. **Power on** — flip the switch, ESP32-S3 boots Xiaozhi firmware
2. **Connect** — auto-connects to configured Wi-Fi
3. **Listen** — OLED shows "Listening...", microphone captures voice
4. **Process** — speech is sent to cloud AI for recognition
5. **Respond** — AI answer plays through the speaker
6. **Display** — OLED updates with conversation state

No custom PCB. No 3D-printed enclosure. All off-the-shelf modules, hand-soldered, housed in a transparent plastic case that shows every component.

## Tech Stack

- **Firmware:** [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) — open-source AI voice assistant platform. Without Xiaozhi, the device would not function.
- **MCU:** ESP32-S3 (Wi-Fi 802.11 b/g/n, BLE 5.0)
- **Display:** SSD1306 128x64 OLED via I2C
- **Build:** Hand-soldered off-the-shelf modules
- **Power:** 3.7V Li-Po 400mAh, charges via USB-C

## Build Notes

1. Source the Xiaozhi ESP32-S3 module (AliExpress or Taobao)
2. Flash the Xiaozhi firmware via USB-C (PlatformIO or ESP-IDF)
3. Configure Wi-Fi credentials in firmware settings
4. Connect OLED via I2C (SDA/SCL pins)
5. Wire microphone and speaker to audio pins
6. Connect Li-Po battery through charging module
7. Add power switch inline with battery
8. Mount everything in the transparent case
9. Attach PCB antenna for better Wi-Fi range

## Gallery

![Hero](assets/hero-ai-assistant.png)

*AI-generated hero image — minimalist desk setup*

![Front](5339066244025489832.jpg)

*Working device — OLED showing "Listening...", Wi-Fi connected*

![Internals](5339066244025489825.jpg)

*All components visible — battery, antenna, speaker, boards*

![In hand](5339447199034712522.jpg)

*Scale reference — fits comfortably in a palm*

## Tools & Skills

- ESP32 firmware flashing (PlatformIO)
- Hand soldering (SMD and through-hole)
- I2C wiring and debugging
- Component sourcing (AliExpress)

## Links

- [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) — base firmware (open-source)
- [ESP-IDF](https://github.com/espressif/esp-idf) — build framework
- [Pocket AI v2](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant-2.0) — next version
- [Pocket AI v3](https://github.com/Vitalymt/Pocket-AI-Voice-Assistant-3.0) — latest version

## Contact

- Telegram: [@hitdata](https://t.me/hitdata)

## License

Proprietary. All rights reserved.

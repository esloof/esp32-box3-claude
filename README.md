# Talk to Claude on an ESP32-S3-BOX-3

An ESPHome configuration that turns the ESP32-S3-BOX-3 into a voice assistant for Home Assistant, with Claude as the conversation agent.

[![Watch the video](images/video-thumbnail.jpg)](https://youtu.be/-IrjT0GoNmc)

Read the story behind it: **[Talking to Claude on a tiny ESP32 box](https://www.ntpro.nl/blog/archives/3915-Talking-to-Claude-on-a-tiny-ESP32-box.html)**.

## How it works

1. The BOX-3 recognises "Okay Nabu" on the device (`micro_wake_word`).
2. Home Assistant converts speech to text.
3. Home Assistant handles simple commands itself; other requests go to Claude.
4. The answer is played through the speaker of the BOX-3.

## Mute button

The button on top cuts the microphone in hardware. While it is off, the display shows "Microphone off", and Home Assistant shows the state as **Mute button**. The **Mute** switch in Home Assistant shows the same message.

Without this change, speech recognition did not work after unmuting until the device was restarted. The likely cause is that the microphone chip (ES7210) loses its settings, which ESPHome only writes at startup. This configuration writes them again when you unmute.

## Requirements

- ESP32-S3-BOX-3 and a USB-C data cable
- Home Assistant and ESPHome 2026.4.0 or newer (built with 2026.11.1)
- The Anthropic integration in Home Assistant, with an API key
- Speech-to-text and text-to-speech, for example Home Assistant's cloud service
- 2.4 GHz Wi-Fi

## Installation

1. Copy `box3-claude.yaml` to your ESPHome configuration folder.
2. Add the entries from `secrets.yaml.example` to your `secrets.yaml` and fill in your own values.
3. Build the firmware: `esphome compile box3-claude.yaml`.
4. Flash `firmware.factory.bin` with Chrome via <https://web.esphome.io>. This replaces the current firmware, so make a backup if you need it.
5. In Home Assistant, add the discovered device under **Settings → Devices & services** and enter your `box3_api_key`.
6. Set **Assistant** on the device page to the assistant that uses Claude.

The firmware file contains your Wi-Fi password and keys. Don't share it.

## Credits and license

Based on [esphome/wake-word-voice-assistants](https://github.com/esphome/wake-word-voice-assistants), licensed under Apache-2.0. See [LICENSE](LICENSE). The changes are listed at the top of `box3-claude.yaml`.

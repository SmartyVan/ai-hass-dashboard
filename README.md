<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SmartyVan/ai-hass-dashboard/main/assets/smarty-van-cream.png">
  <img width="300" alt="Smarty Van" src="https://raw.githubusercontent.com/SmartyVan/ai-hass-dashboard/main/assets/smarty-van-ink.png"/>
</picture>


# AI Home Assistant dashboard by [SmartyVan](https://www.youtube.com/@SmartyVan)
[![Join our Discord](https://img.shields.io/discord/1303421267545821245?label=Join%20Discord&logo=discord)](https://discord.gg/3rqeqES3zP)
[![YouTube](https://img.shields.io/badge/YouTube-Smarty%20Van-red?logo=youtube&logoColor=white)](https://www.youtube.com/@SmartyVan)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-donate-yellow.svg)](https://www.buymeacoffee.com/smartyvan)

### 📺 Watch the [YouTube video](https://youtu.be/W1GCiaXZdEQ) about this project:
[<img width="350" alt="This $70 Home Assistant Dashboard Isn't a Tablet" src="https://img.youtube.com/vi/W1GCiaXZdEQ/maxresdefault.jpg"/>](https://youtu.be/W1GCiaXZdEQ)

A playbook for building your own Home Assistant dashboard as **firmware** on an ESP32-P4 touch screen, with an AI
coding agent doing the design, the code, the testing and the updates. No tablet, no Android, no browser, no kiosk
app, and no code written by hand.

It comes from building the dashboard in our van: a 10.1" panel on the wall and a 4" one beside it.

## How to use it

1. Open a session with an AI coding agent that can build code in the cloud (we used Claude Code).
2. Give it this repository, or just [`PLAYBOOK.md`](PLAYBOOK.md), and say:

   > Read PLAYBOOK.md and guide me through building my own Home Assistant dashboard.

3. Answer its questions. It will explain the steps, ask which screen you have or want, ask what you can share from
   Home Assistant, and adjust to how much help you want along the way.

The playbook is written for the agent, but it is plain English and worth a read if you want to know what you're
getting into.

## The six steps

1. **Explain.** Tell your agent what you want, in plain language. Give it your Home Assistant entity states and, if
   you have them, your existing dashboards. Starting from entity states alone works too.
2. **Design.** The agent mocks up the screens as pictures. Give feedback until the look is right.
3. **Build.** The agent writes the firmware with ESP-IDF and LVGL 9, in a private GitHub repository of yours.
4. **Verify.** The panel's real interface code runs in the agent's cloud session. It draws every page to an image
   and runs scripted taps and drags before anything goes to the panel.
5. **Publish.** The agent builds the firmware and uploads it to a Cloudflare R2 bucket. A Cloudflare Worker serves
   it, only to panels that hold the key.
6. **Update.** The panel checks in, downloads over Wi-Fi and restarts. If a build doesn't start, the panel falls
   back to the last good one.

After the first install, a change is a sentence to your agent and a few minutes' wait. Nothing is installed or
changed in Home Assistant except one long-lived access token, which is stored on the display.

## What you need

- Home Assistant, already running the things you want on the dashboard.
- An ESP32-P4 touch screen (below), a USB-C data cable and a 5 V 2 A USB charger.
- An AI coding agent that can run builds in the cloud, and a GitHub account for the code.
- A Cloudflare account, for over-the-air updates. The free plan covered ours.
- A computer with Chrome or Edge, once, for the first install.
- 2.4 GHz Wi-Fi where the panel will live.

### Screens

Some of these are affiliate links: we may earn a commission if you buy through them, at no cost to you.

| Screen | Size | Tried by us | Link |
|---|---|---|---|
| Guition JC8012P4A1C | 10.1", 800 x 1280 | Yes, the one in the video | [AliExpress](https://s.click.aliexpress.com/e/_c3Pyh9WS) |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-4B | 4" square, 720 x 720 | Yes, our small panel | [Waveshare](https://www.waveshare.com/esp32-p4-wifi6-touch-lcd-4b.htm?sku=31416&aff_id=140372) |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-10.1 (and 8") | 10.1" or 8", 800 x 1280 | No | [Waveshare](https://www.waveshare.com/esp32-p4-wifi6-touch-lcd-7-8-10.1.htm?&aff_id=140372) |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-7B | 7" wide, 1024 x 600 | No | [Waveshare](https://www.waveshare.com/esp32-p4-wifi6-touch-lcd-7b.htm?sku=32510&aff_id=140372) |
| Waveshare ESP32-P4-WIFI6-Touch-LCD-4.3 | 4.3", 480 x 800 | No | [Waveshare](https://www.waveshare.com/esp32-p4-wifi6-touch-lcd-4.3.htm?sku=33874&aff_id=140372) |

All of them pair an ESP32-P4 with an ESP32-C6 for Wi-Fi, so the method is the same. A screen we haven't tried needs
its pins and display settings worked out first; the playbook tells your agent how to go about it.

## What's in this repository

- [`PLAYBOOK.md`](PLAYBOOK.md): the guide for your agent. The steps above in detail, the questions to ask you, the
  rules for handling your secrets, and the problems we hit so your agent can avoid them.
- This README.

Our own firmware isn't here. It is wired to our van's devices and wouldn't run anywhere else as it is. The playbook
describes the method, and your agent writes firmware for your setup.

What the playbook covers: Home Assistant dashboards on ESP32-P4 firmware, including cameras, themes, over-the-air
updates and a second screen. It also tells your agent to ask whether you want pages fed by other services. It
doesn't cover the phone version shown in the video.

## Keeping secrets out

The files you give the agent can hold secrets: a dashboard configuration may contain an alarm code or an API key,
and an entity states file holds tokens, locations and device names. The playbook tells the agent how to handle
them. The short version: nothing secret goes into the chat, the repository or the firmware. Tokens are typed into
the panel's own setup page and stay on the panel.

## If you'd rather not build one

- Ready-made firmware dashboards for ESP32 screens: [EspControl](https://github.com/jtenniswood/espcontrol),
  [Tessera](https://github.com/MaxGramser/homeassistant_espscreen) and
  [HomeTiles](https://github.com/GalusPeres/HomeTiles).
- A wall display that works out of the box: the
  [ROAMiQ Display Screen](https://smartyvan.com/products/roamiq-display-screen) in our store.

## Licence

The playbook and this README are free to use, adapt and share, including commercially, with credit to Smarty Van:
[Creative Commons Attribution 4.0](LICENSE). The firmware your agent writes for you is yours.

The playbook was written with an AI agent, under Mike's direction, from the work of building our own dashboard.

Questions: the [Smarty Van Discord](https://discord.gg/3rqeqES3zP) or hello@smartyvan.com.

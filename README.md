# CC1101 RF proxy for ESPHome

Turns an ESP32 and a cheap CC1101 radio module into a transmitter and receiver for Home Assistant's
[radio frequency](https://www.home-assistant.io/integrations/radio_frequency/) platform.

CC1101 modules are often tens of ppm off frequency, which can be enough for a device to ignore them. A **Frequency
Offset** setting in Home Assistant corrects that.

> **Status: early.** On one ESP32 board, this package has received two kinds of 304 MHz fan remote, and the same radio
> setup in a test firmware has switched a real fan light. Sending through Home Assistant, and the return to listening
> after a send, have not been tested yet. The ESP8266 and ESP32-C3 versions compile but have not been run.

You need ESPHome 2026.12 or later and Home Assistant 2026.5 or later.

## Wiring

Power the CC1101 from **3.3 V, never 5 V**, and attach an antenna before sending.

| CC1101 | ESP32-WROOM-32 | ESP8266 NodeMCU |
| --- | --- | --- |
| VCC | 3V3 | 3V3 |
| GND | GND | GND |
| SCK | GPIO18 | GPIO14 (D5) |
| MISO (SO) | GPIO19 | GPIO12 (D6) |
| MOSI (SI) | GPIO23 | GPIO13 (D7) |
| CSN | GPIO5 | GPIO15 (D8) |
| GDO0 (send) | GPIO4 | GPIO5 (D1) |
| GDO2 (receive) | GPIO16 | GPIO4 (D2) |

ESPHome warns that GPIO5 is a strapping pin on the ESP32. That is fine here, because CSN is high when idle.

## Install

### Write the config in Device Builder

Create a device in ESPHome Device Builder and give it this config
([`examples/esp32.yaml`](examples/esp32.yaml), or [`examples/esp8266.yaml`](examples/esp8266.yaml) for an ESP8266):

```yaml
substitutions:
  name: rf-proxy-a1b2c3         # any unique name. Boards you adopt get the end of their MAC address here
  friendly_name: RF Proxy a1b2c3

packages:
  agreen.cc1101-rf-proxy: github://agreen/esphome-cc1101-rf-proxy/cc1101-rf-proxy-esp32.yaml@main

esphome:
  name: ${name}
  name_add_mac_suffix: false    # the name above is already complete
  friendly_name: ${friendly_name}

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - id: !extend ota_esphome
    encryption:                 # wireless updates need the same key

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

**More than one board?** Each gets its own config with its own name, such as `rf-proxy-9f3c21`. `name_add_mac_suffix` is
`true` in the shared firmware file, so new boards name themselves that way, and `false` here, so that Device Builder and
the board agree on one exact name.

Wi-Fi details and keys stay in your own config and secrets. The first install on a new board goes over USB.

If the board can't join your Wi-Fi it opens a hotspot without a password, and anyone who joins that can load new firmware.
To close it off, add `ap: password: ...` under `wifi:`.

### Or flash first and let Device Builder adopt it

1. Install [`cc1101-rf-proxy-esp32.yaml`](cc1101-rf-proxy-esp32.yaml) on the board over USB. It contains no Wi-Fi details or keys.
2. Give the board your Wi-Fi details, over USB from [web.esphome.io](https://web.esphome.io/) or by joining its hotspot.
3. Device Builder shows it as discovered. Choose to take control of it, and it writes the config for you.
4. Add the `ota:` lines from the example, so wireless updates need your key.

Until you adopt it, anyone on your network can update the board, so don't leave it like that.

## Settings

Set any of these under `substitutions:` in your own config:

| Name | Default | What it is |
| --- | --- | --- |
| `output_power` | `"10"` | Transmit power in dBm. 10 is the maximum |
| `listen_frequency` | `"304150000"` | Middle of the range it listens to, in Hz |
| `filter_bandwidth` | `"406kHz"` | Width of that range |
| `initial_offset_ppm` | `"0"` | Frequency Offset on a new board. After that, change it in Home Assistant |
| `board` | `esp32dev` or `nodemcuv2` | The ESPHome name of your board |
| `clk_pin`, `miso_pin`, `mosi_pin`, `cs_pin`, `gdo0_pin`, `gdo2_pin` | see Wiring | Pins, written like `GPIO4` |

What you may send, and at what power, depends on where you live.

## What you get in Home Assistant

- **RF Transmitter** and **RF Receiver**, for integrations that use the radio frequency platform. The receiver
  listens from 303.95 to 304.35 MHz, which covers several ceiling fan remotes, and returns there after each send. The
  transmitter covers 300-348, 387-464 and 779-928 MHz, and other requests are refused.
- **Frequency Offset**: the correction in ppm, from -200 to 200. Positive tunes higher. The board remembers it.

## Finding your offset

Every module needs its own value. Leave it at 0 if your devices respond well. Otherwise, with an SDR whose own error is
small or known:

1. Set Frequency Offset to 0 and send something at a known frequency.
2. Measure the frequency that really came out.
3. Set the offset to `(wanted - measured) / wanted * 1000000`.

For example, 433.920 MHz that comes out as 433.900 needs +46.1 ppm. One value is right for all frequencies, because the
error comes from the module's crystal.

## A different board or different wiring

The package comes with a default board and pins, and your own config wins over both. Put what differs under
`substitutions:`, for example only two pins:

```yaml
substitutions:
  gdo0_pin: GPIO25
  gdo2_pin: GPIO26
```

The board works the same way. [`examples/esp32-c3.yaml`](examples/esp32-c3.yaml) runs the package on an ESP32-C3 with its
own wiring:

```yaml
substitutions:
  board: esp32-c3-devkitm-1
  clk_pin: GPIO4
  miso_pin: GPIO5
  mosi_pin: GPIO6
  cs_pin: GPIO7
  gdo0_pin: GPIO10
  gdo2_pin: GPIO3
```

It compiles, but has not been run on a board. On another ESP32 type, set all the pins, because the defaults may not
exist or may be in use there. An ESP8266 is a different chip family, so it has its own firmware file.

To leave out the Wi-Fi hotspot and the other extras, point at a file in [`boards`](boards) instead. Those hold only the
chip, pins and radio, so your config then needs its own `logger`, `api`, `ota` and `wifi`.

| File | What it holds |
| --- | --- |
| `packages/radio.yaml` | Send, receive, tuning and the Home Assistant entities |
| `boards/` | Chip and pins for each board |
| `cc1101-rf-proxy-*.yaml` | Complete firmware for a new board, ready to adopt. This is what your config points to |
| `examples/` | Configs to copy |

## License

[MIT](LICENSE)

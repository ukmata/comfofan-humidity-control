# ComfoFan humidity control (ESP32 + Home Assistant)

I started this project to make my ventilation system smart. I wanted it to respond to sensors automatically, and I wanted to be able to turn it on from my phone.

Controls a Zehnder ComfoFan S Hygro via its 0-10V input, using an ESP32 PWM output and a PWM-to-0-10V module.
Home Assistant sets presets (10%, 50%, 80%) and runs humidity-triggered boosts with a 45-minute cap.

![ComfoFan interior with the PWM-to-0-10V module installed](docs/photos/comfofan-fan-interior-pwm-module.jpg)

## Hardware
- ESP32 (esp32dev board)
- PWM-to-0-10V module (3.3V input, jumper set to 5V, 12-30V supply from the ComfoFan 12V)
- Zigbee humidity sensor in the bathroom
- Wireless wall switch for the ComfoFan (still in use)
- Home Assistant

![Wireless wall switch for the ComfoFan](docs/photos/wireless-wall-switch.jpg)

Wireless wall switch: buttons 1 and 3 on the left, button 2 and a timer symbol on the right.

## Installation

### 1. Wire the hardware
Follow [docs/wiring.md](docs/wiring.md). Power the module from the ComfoFan 12V output, with the module jumper set to 5V.

### 2. Flash the ESP32 with ESPHome
1. Copy [esphome/secrets.yaml.example](esphome/secrets.yaml.example) to `esphome/secrets.yaml` and fill in your Wi-Fi details, API key and OTA password. Don't commit the real file.
2. Install ESPHome, either as the Home Assistant add-on or with `pip install esphome`.
3. Flash [esphome/comfofan-control.yaml](esphome/comfofan-control.yaml) over USB the first time, then over Wi-Fi.
4. Check the device appears under Settings → Devices & services → ESPHome.

### 3. Add the Home Assistant files
1. Copy [homeassistant/timers.yaml](homeassistant/timers.yaml), [scripts.yaml](homeassistant/scripts.yaml) and [automations.yaml](homeassistant/automations.yaml) into your config, or merge them into your existing files.
   If you use the Home Assistant UI editor rather than files, paste the YAML from each file into the matching editor instead.
2. Replace `sensor.bathroom_humidity` in [automations.yaml](homeassistant/automations.yaml) with your humidity sensor's entity ID. Any humidity sensor works, such as a Zigbee sensor added through Zigbee Home Automation (ZHA) or Zigbee2MQTT.
3. Replace the fan entity ID in all three files with your own. Find it under Settings → Entities.
4. Check the configuration, then restart Home Assistant.

### 4. Check the fan
Run the Ventilation Low, Medium and High scripts. If you have a multimeter, compare the output voltage with the table in [docs/wiring.md](docs/wiring.md).

## Known limits
- Open issue: the fan sometimes did not stop after 15 minutes. Cause not yet confirmed.
- The 15-minute boost script is not included: it is untested.

See [docs/wiring.md](docs/wiring.md) for wiring and measured voltages.

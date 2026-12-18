# ComfoFan humidity control (ESP32 + Home Assistant)

I started this project to make my ventilation system smart. I wanted it to respond to sensors automatically and to turn it on from my phone.

This project controls a Zehnder ComfoFan S Hygro through its 0–10V input, using an ESP32 PWM output and a PWM-to-0–10V module. Home Assistant sets three presets (10%, 50% and 80%) and runs humidity-triggered boosts, capped at 45 minutes.

## Hardware
- ESP32 (esp32dev board)
- PWM-to-0–10V module (3.3V input, jumper set to 5V, 12–30V supply from the ComfoFan 12V)
- Aqara Zigbee temperature and humidity sensor in the bathroom
- Wireless wall switch for the ComfoFan (still in use)
- Home Assistant Green

Wireless wall switch (RFZ): buttons 1, 2 and 3 set the fan to speed 1, 2 and 3. In our installation, the runs we noticed lasted about 15 minutes. The RFZ manual lists 10 minutes for a short press of button 3 and 30 minutes for a long press, so timings may differ.

RFZ manual (Zehnder): [download from Zehnder](https://zehnder.picturepark.com/v/k4gwIuvF/)

## Photos
Click a photo to open it at full size.

<table>
<tr>
<td align="center" valign="top"><a href="docs/photos/comfofan-fan-interior-pwm-module.jpg"><img src="docs/photos/comfofan-fan-interior-pwm-module.jpg" width="160" alt="Fan interior and PWM module"></a><br>Fan interior and PWM module</td>
<td align="center" valign="top"><a href="docs/photos/comfofan-pcb-terminals.jpg"><img src="docs/photos/comfofan-pcb-terminals.jpg" width="160" alt="ComfoFan PCB and terminals"></a><br>ComfoFan PCB and terminals</td>
<td align="center" valign="top"><a href="docs/photos/comfofan-pcb-dip-switches-closeup.jpg"><img src="docs/photos/comfofan-pcb-dip-switches-closeup.jpg" width="160" alt="PCB DIP switches close-up"></a><br>PCB DIP switches close-up</td>
<td align="center" valign="top"><a href="docs/photos/esp32-board-pin-labels.jpg"><img src="docs/photos/esp32-board-pin-labels.jpg" width="160" alt="ESP32 pin labels"></a><br>ESP32 pin labels</td>
</tr>
<tr>
<td align="center" valign="top"><a href="docs/photos/esp32-powered-on.jpg"><img src="docs/photos/esp32-powered-on.jpg" width="160" alt="ESP32 powered on"></a><br>ESP32 powered on</td>
<td align="center" valign="top"><a href="docs/photos/wireless-wall-switch.jpg"><img src="docs/photos/wireless-wall-switch.jpg" width="160" alt="Wireless wall switch (RFZ)"></a><br>Wireless wall switch (RFZ)</td>
<td align="center" valign="top"><a href="docs/photos/aqara-temp-humidity-sensor.jpg"><img src="docs/photos/aqara-temp-humidity-sensor.jpg" width="160" alt="Aqara temperature and humidity sensor"></a><br>Aqara temperature and humidity sensor</td>
<td align="center" valign="top"><a href="docs/photos/home-assistant-green.jpg"><img src="docs/photos/home-assistant-green.jpg" width="160" alt="Home Assistant Green"></a><br>Home Assistant Green</td>
</tr>
</table>

## How it works

**Boost (humidity above 65%):** Between 07:00 and 01:00, if humidity stays above 65% for 2 minutes, the fan runs at 80% and the 45-minute boost timer starts. Boosts don't run overnight.

**Keep-alive (every 5 minutes):** While the timer is running and humidity is still above 65%, the high-speed command is sent again every 5 minutes. This keeps the fan at high speed for the whole boost. The ComfoFan appears to drop back to its default after about 15 minutes without a new command, so the command is sent again.

**Stop (humidity below 55%):** The fan turns off and the timer is cancelled. Turning off at 55% rather than 65% stops the fan switching on and off when humidity hovers near one value.

**Timer finished:** When the 45 minutes end, the fan drops to 10% instead of turning off, so there's still background air flow.

**Scripts:** `ventilation_low` (10%), `ventilation_medium` (50%) and `ventilation_high` (80%) only set the fan speed. They have no timer, so the keep-alive can call them repeatedly without restarting anything.

The 15-minute boost script isn't included. It's untested, and it would need its own timer.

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

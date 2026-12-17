# ComfoFan humidity control (ESP32 + Home Assistant)

Controls a Zehnder ComfoFan S Hygro via its 0-10V input, using an ESP32 PWM output and a PWM-to-0-10V module.
Home Assistant sets presets (10%, 50%, 80%) and runs humidity-triggered boosts with a 45-minute cap.

![ComfoFan interior with the PWM-to-0-10V module installed](docs/photos/comfofan-fan-interior-pwm-module.jpg)

## Hardware
- ESP32 (esp32dev board)
- PWM-to-0-10V module (3.3V input, jumper set to 5V, 12-30V supply from the ComfoFan 12V)
- Zigbee humidity sensor in the bathroom
- Home Assistant

## Known limits
- Open issue: the fan sometimes did not stop after 15 minutes. Cause not yet confirmed.
- The 15-minute boost script is not included: it is untested.

See `docs/wiring.md` for wiring and measured voltages.

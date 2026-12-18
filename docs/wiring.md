# Wiring

- ESP32 GPIO18 to module DIN+ (signal)
- ESP32 GND to module DIN- (GND)
- Module jumper set to 5V
- Module supply: 12-30V from the ComfoFan 12V output
- Module AO and GND to the ComfoFan 0-10V input

## Measured output (ComfoFan 0-10V port)
- 10%: about 1 V
- 50%: 4.87 V
- 80%: 7.56 V
- 100%: about 9.x V

Reference from Zehnder: below 0.8 V off; 1.0-9.7 V linear; above 9.7 V maximum.

## Photo: ComfoFan PCB and terminals
![ComfoFan PCB with 0-10V terminal block and DIP switches](photos/comfofan-pcb-terminals.jpg)

## Photo: PWM-to-0–10V module
The module with its 3.3P-10V label. Wire the signal from GPIO18 to DIN+ and GND to DIN-, with the jumper on 5V.

![PWM-to-0–10V module (3.3P-10V)](photos/pwm-to-0-10v-module.jpg)

## Photo: fan interior and PWM module
![ComfoFan interior with the PWM-to-0-10V module wired in](photos/comfofan-fan-interior-pwm-module.jpg)

## Photo: PCB DIP switches close-up
![ComfoFan PCB close-up showing DIP switches and terminals](photos/comfofan-pcb-dip-switches-closeup.jpg)

## Photo: ESP32 board, pin labels
![ESP32 dev board with pin labels](photos/esp32-board-pin-labels.jpg)

## Photo: ESP32 powered on
![ESP32 board powered over USB](photos/esp32-powered-on.jpg)

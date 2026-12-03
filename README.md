# Smart Wireless Switch for Apple Home

A 433 MHz wireless switch and relay set from the shop, with an ESP32 slipped in between — so the lamp is switched both
from the wall button you already have and from Apple Home. No neutral wire at the switch, no gateway, no cloud.

- Wall button: battery powered, talks to the relay over 433 MHz, no wires at all.
- Relay: hides at the lamp and does the actual switching.
- ESP32: sits between the relay's controller and its output transistor, through two optocouplers.
- Case: 3D-printed, the models are in this repository.

Files worth knowing about: [wiring/](wiring) — schematic and Fritzing source, [3d models/](3d%20models) — case and lid.
Questions are welcome in my [Telegram channel](https://t.me/drone_tales).

> **Safety first.** The relay board uses a transformerless power supply without galvanic isolation from the 220 V
> mains. Everything you touch on it is live. Work with the breaker off and never probe the board while it is plugged
> in. The ESP32, its button and its LED must be powered from a **separate, fully isolated** 5 V supply — otherwise
> the magic smoke comes out very quickly. If you are not confident working with mains voltage, ask an electrician.

**Components used**

- Wireless switch and relay set (433 MHz) - 1 pc. — the relay is modified, the button is reused as is
- ESP32C3FN4 Super Mini - 1 pc.
- 2N3904 transistor - 2 pcs. — the two optocoupler channels
- NEC2561 optocoupler - 2 pcs. — one for each direction between the relay board and the ESP32
- Button with a built-in LED - 1 pc. — the new wall switch
- 1 kΩ resistor - 4 pcs.
- 10 kΩ resistor - 3 pcs.
- 150 Ω resistor - 1 pc.
- 330 Ω resistor - 1 pc.
- 5 V 1 A power supply - 1 pc. — **must be isolated from the mains**

**Arduino libraries used**

- esp32 by Espressif Systems - 3.3.7
- HomeSpan - 2.1.7

**Arduino IDE settings**

- Board: ESP32C3 Dev Module
- ESP CDC On Boot: Enabled
- CPU Frequency: 80MHz (WiFi)
- Core Debug Level: None
- Erase All Flash Before Sketch Upload: Disabled
- Flash frequency: 80Mhz
- Flash Mode: QIO
- Flash Size: 4MB (32Mb)
- JTAG Adapter: Disabled
- Partition Scheme: Huge APP (3MB No OTA/1MB SPIFFS)
- Upload Speed: 921600
- Zigbee Mode: Disabled
- Programmer: Esptool

## How it works

On the relay board the controller drives transistor Q1 through resistor **R3**, and Q1 switches the relay coil. R3 is
removed, which cuts the controller off from the transistor and gives us two separate points to work with:

- the **controller output** (top pad of R3) — it carries the relay state as a plain level: high when the relay is
  closed, low when it is open;
- the **transistor base** (bottom pad of R3) — whoever pulls this up switches the relay.

Both points go to the adapter board through optocouplers, one per direction, so the ESP32 never touches the mains side
electrically:

- **Relay → ESP32:** the controller output is read on GPIO10. Any change of this level means the wall button was
  pressed, so the firmware toggles its own state;
- **ESP32 → relay:** GPIO3 drives the base of Q1, so the firmware can switch the relay regardless of what the
  original controller is doing.

Because the firmware keeps the only truth about the state, the wall button and the Home app never fight: a press on
either side ends with the relay driven to the state the ESP32 holds.

## Wiring

![Wiring diagram](wiring/SmartRfSwitchWiring.png)

The full schematic, editable in [Fritzing](https://fritzing.org/), is in `wiring/SmartRfSwitch.fzz`.

| Connector | Signal | Goes to |
|-----------|--------|---------|
| J2 | SWITCH SIGNAL | controller output on the relay board (top pad of R3), read by GPIO10 |
| J2 | RELAY SWITCH | base of Q1 on the relay board (bottom pad of R3), driven by GPIO3 |
| J2 | RELAY GND | any "-" point on the relay board — there is a convenient one next to R2 |
| J1.1 | BTN+ / BTN− | GPIO9 / GND — the HomeSpan control button |
| J1.2 | BTN LED+ / BTN LED− | 5 V / LED in the button, driven from GPIO8 |
| J3 | 5 V / GND | the separate isolated supply for the ESP32 |

Only three wires go to the relay board; R3 has to be unsoldered first.

## 3D printed case

Two models in [`3d models/`](3d%20models):

- `RfSwitchCase.stl` — the body;
- `RfSwitchTopCase.stl` — the lid.

Print both, put the adapter board and the ESP32 inside, and route the three wires to the relay board.

## First start and pairing

1. Flash the sketch and open the Serial Monitor at **115200**.
2. On the first boot, HomeSpan opens its own Wi-Fi access point for setup. The network name and password are printed
   on the serial console.
3. Join that network from your phone and add the accessory in the Home app with the setup code **631-45-322**
   (eight digits `63145322`, as set in the firmware).
4. After pairing, the device joins your home Wi-Fi and appears in the Home app as a lamp.

The device needs a **2.4 GHz** network — the ESP32-C3 has no 5 GHz radio.

The button on GPIO9 is the HomeSpan service button. It is used for setup only: it puts the device back into pairing
mode and resets the HomeKit pairing. See the [HomeSpan documentation](https://github.com/HomeSpan/HomeSpan) for the
exact gestures.

## Behaviour notes

- The firmware starts with the relay **off** and drives the control line low, so after a power cut the light stays off
  until someone switches it on.
- The state is not stored in NVS. HomeKit also starts from "off" after a reboot.
- There is **no OTA**: the partition scheme is `Huge APP`, so updates are done over USB.
- The pairing code is fixed in the sketch (`homeSpan.setPairingCode("63145322")`).
- If the Home app and the wall button ever disagree, press the wall button once: the firmware toggles its state and
  then drives the relay to match, so they come back in sync.

## Troubleshooting

- **The device does not appear in the Home app** — check the setup code and that the phone is on a 2.4 GHz network.
  Press the service button to reset the HomeKit pairing and try again.
- **The wall button does nothing** — check the SWITCH SIGNAL wire and that GPIO10 really sees the controller output.
  Remember that R3 must be removed, otherwise the controller keeps driving the transistor itself.
- **The light does not switch from the Home app** — check the RELAY SWITCH wire and the common ground at J2.
- **Nothing works at all after a reboot** — the ESP32 side needs its own isolated 5 V supply; the relay will not power
  it.
- **Serial output is empty** — `ESP CDC On Boot` must be enabled and the monitor speed must be 115200.

## The story

Smart bulbs, smart relays and other "smart" devices are cool. But at 3 a.m., when everyone is asleep, shouting
"Hey Siri! Turn on the kitchen light" is not the best idea — and reaching for a phone every time is not great either.
So you cannot do without switches.

The first impulse was to buy a switch that works with Apple Home. Most of them came from the Chinese market with their
own app in the middle, and nearly all of them needed pre-installed wiring, a ZigBee gateway, or both. The second idea —
buy any switch and bridge it through HomeBridge — hit the same wall.

> By "pre-installed wiring" I mean phase and neutral brought to the switch. Normally a switch box has just two wires:
> phase in and phase out to the lamp. There is no neutral there — which is exactly why most smart switches do not fit.

Then I found something better: a full-size switch with a 433 MHz relay. The button runs on a battery, and only the
relay is wired — at the chandelier. No special wiring needed.

<img width="1200" height="774" alt="Wireless switch and relay set" src="https://github.com/user-attachments/assets/71024160-a91a-4c7d-8ef9-c77a1872dfa5" />

The button did not interest me much — a plain RF transmitter that works. The relay did. The case is not glued, not
soldered, and opens easily. Here is what came out of the white box:

<img width="1200" height="1041" alt="Relay board teardown" src="https://github.com/user-attachments/assets/cde664a8-2a51-459b-aa31-f9d86a19ea73" />

On the right is the transformerless power supply on a diode bridge BD1, an unmarked regulator U2 (IVAP302 — if you know
what it is, write in the comments), and passives. On the left is the relay control circuit: an RF chip U4, a
microcontroller U3 (FMD FT60E011A), and transistor Q1 driving the relay. The relay is marked **BRD-SS-105LMF**, so it
is a 5 V coil — which hints that the circuit runs at 5 V.

Q1 works as a switch: the microcontroller could never supply the coil current by itself, and would burn out if it tried.
Diode D1 suppresses the inductive kick from the coil.

Before poking around with an oscilloscope, the power question had to be solved — probing a board fed straight from
220 V is a bad idea. I powered it after the diode bridge from a lab supply, and it started at 12 V.

With no button press the line from the RF chip to the controller is quiet, with occasional noise:

<img width="800" height="480" alt="Idle signal" src="https://github.com/user-attachments/assets/9afa8492-b67a-477f-aa81-d77b50be7eec" />

A press produces a long sequence — the button code — at a clean 5 V level:

<img width="800" height="480" alt="Button press signal" src="https://github.com/user-attachments/assets/5a73dc86-0c78-4c6d-baad-56f24bb49a33" />

I did not want to decode and emulate that protocol, so I looked at the relay control line instead: a steady high level
when the relay is closed, a steady low when it is open. That is all the ESP32 needs.

So the connection is made in the break between the controller and Q1 — R3 is unsoldered and replaced by two optocoupled
channels:

<img width="1200" height="494" alt="Connection diagram" src="https://github.com/user-attachments/assets/923502a1-b7ec-4e81-9c78-a542090c3793" />

That is the board after the modification — three wires to the relay board, a button with an LED on the other side:

<img width="1200" height="1041" alt="Adapter board" src="https://github.com/user-attachments/assets/9198605e-8f63-4c32-ba86-7cc467757a48" />

Powering everything from the relay's own supply did not work out: that circuit only starts from 12 V, and I did not
want to unsolder half of it — the ability to return the relay to its original state matters more. So the ESP32 got its
own isolated 5 V supply.

> If you ever want to power the relay from your own supply, apply 12 V to the output pads of the diode bridge (left
> is "+", right is "−") and **unsolder the bridge first**. The circuit draws less than 100 mA at 12 V.

A small box was printed, the button was connected — and that is the whole build:

<img width="1200" height="636" alt="Assembled switch" src="https://github.com/user-attachments/assets/4875408d-8865-4866-8cbd-5699a69b8152" />

The firmware logic is simple: the control signal is a level, so an interrupt on its change tells us the button was
pressed, and what to do next depends only on the ESP32's own state. That is what lets both the wall button and Apple
Home drive the same relay without stepping on each other.

## License

GPL-3.0 — see [LICENSE](LICENSE).

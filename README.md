# Smart RF Switch for Apple Home

![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-blue)
![Platform: ESP32-C3](https://img.shields.io/badge/platform-ESP32--C3-informational)
![Connectivity: 433 MHz + Wi-Fi](https://img.shields.io/badge/connectivity-433%20MHz%20%2B%20Wi--Fi-informational)
![Firmware: HomeSpan](https://img.shields.io/badge/firmware-HomeSpan-success)
![OTA: enabled](https://img.shields.io/badge/OTA-enabled-success)
![Apple Home: HomeKit](https://img.shields.io/badge/Apple%20Home-HomeKit-success)

A 433 MHz wireless switch and relay set from the shop, with an ESP32 slipped in between — so the lamp is switched both
from the wall button you already have and from Apple Home. No neutral wire at the switch, no gateway, no cloud.

<img width="1280" height="640" alt="Smart RF Switch for Apple Home" src=".github/social-preview.png" />

- **Wall button** — battery powered, talks to the relay over 433 MHz, no wires at all.
- **Relay** — hides at the lamp and does the actual switching.
- **ESP32** — sits between the relay's controller and its output transistor, through two optocouplers.
- **Case** — 3D-printed; the models are in this repository.

Files worth knowing about: [wiring/](wiring) — schematic and Fritzing source, [3d models/](3d%20models) — case and lid.
Questions are welcome in my [Telegram channel](https://t.me/drone_tales).

> **Safety first.** The relay board uses a transformerless power supply without galvanic isolation from the 220 V
> mains. Everything you touch on it is live. Work with the breaker off and never probe the board while it is plugged
> in. The ESP32, its button and its LED must be powered from a **separate, fully isolated** 5 V supply — otherwise
> the magic smoke comes out very quickly. If you are not confident working with mains voltage, ask an electrician.

**Components used**

- Wireless switch and relay set (433 MHz) - 1 pc. — the relay is modified; the RF wall button is reused as is
- ESP32C3FN4 Super Mini - 1 pc.
- 2N3904 transistor - 2 pcs. — driver for the service-button LED; compensates the onboard LED inversion
- NEC2561 optocoupler - 2 pcs. — one for each direction between the relay board and the ESP32
- Button with a built-in LED - 1 pc. — the HomeSpan service button on the case
- 1 kΩ resistor - 4 pcs.
- 10 kΩ resistor - 3 pcs.
- 150 Ω resistor - 1 pc.
- 330 Ω resistor - 1 pc.
- Perfboard or adapter PCB - 1 pc.
- Hookup wire - as needed
- 5 V 1 A power supply - 1 pc. — **must be isolated from the mains**

**Tools**

- Soldering iron, multimeter, oscilloscope, 3D printer.

**Arduino libraries used**

- esp32 by Espressif Systems (board) 3.3.12
- HomeSpan 2.1.8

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
- Partition Scheme: No FS 4MB (2MB APP x2)
- Upload Speed: 921600
- Zigbee Mode: Disabled
- Programmer: Esptool

### Videos

1. [Apple Home: A Smart Wireless Switch for Pennies](https://youtu.be/C4awq37Im1w) — converting a cheap 433 MHz radio relay into a smart switch for Apple Home. Russian audio, English subtitles available.

## Features

- Native HomeKit lamp over Wi-Fi (HAP), paired directly with Apple Home.
- The original battery-powered wall button keeps working over 433 MHz.
- The Home app adds Siri, scenes and automations.
- The ESP32 holds the only state, so the wall button and the Home app do not fight each other.
- OTA firmware updates over Wi-Fi, with rollback if a new image does not start.
- 3D-printed case; no changes to the wall wiring.
- No gateway, no cloud, no account.

## How it works

On the relay board the controller drives transistor Q1 through resistor **R3**, and Q1 switches the relay coil. R3 is
removed, which cuts the controller off from the transistor and gives us two separate points to work with:

- the **controller output** (top pad of R3) — it carries the relay state as a plain level: high when the relay is
  closed, low when it is open;
- the **transistor base** (bottom pad of R3) — whoever pulls this up switches the relay.

Both points go to the adapter board through optocouplers, one per direction, so the ESP32 never touches the mains side
electrically:

- **Relay → ESP32:** the controller output is read on GPIO10. A change of this level means the wall button was
  pressed, so the firmware toggles its own state. Changes closer than `TIME_BETWEEN_PULSES` (1 s) are ignored, so
  contact bounce and RF noise do not produce several toggles; the trade-off is that a second press within 1 s is
  treated as one.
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
| J1.2 | BTN LED+ / BTN LED− | 5 V / LED in the button, driven from GPIO8 through the transistor stage; the LED is non-inverted |
| J3 | 5 V / GND | the separate isolated supply for the ESP32 |

Only three wires go to the relay board; R3 has to be unsoldered first.

Pin summary:

| GPIO | Function |
|---|---|
| GPIO3 | Relay control output to the base of Q1 |
| GPIO8 | Status LED output: onboard LED is active-low; service-button LED is non-inverted |
| GPIO9 | HomeSpan control button |
| GPIO10 | Relay controller output input |

## 3D printed case

Two models in [`3d models/`](3d%20models):

- `RfSwitchCase.stl` — the body;
- `RfSwitchTopCase.stl` — the lid.

Print both, put the adapter board and the ESP32 inside, and route the three wires to the relay board.

## Firmware

The sketch is built with **HomeSpan 2.1.8** and **ESP32 core 3.3.12**. The compiled image uses about 1.5 MB (74%) of
the 2 MB OTA partition and about 51 KB of RAM.

`FIRMWARE_VERSION` (`1.0.4.0`) is defined once and used in the `FirmwareRevision` characteristic.
`homeSpan.setSketchVersion()` also publishes it in the HomeSpan mDNS record and serial log; it is not a HomeKit value.
Bump the constant whenever the firmware changes.

### Network name

The sketch calls `homeSpan.begin(Category::Lighting, "DroneTales RF Switching Lamp", "RfSwitch")`.

- `DroneTales RF Switching Lamp` is the HomeKit and mDNS display name.
- `RfSwitch` is the host name base. HomeSpan appends the device's 6-byte Accessory ID, so the full mDNS/OTA host
  name is `RfSwitch-<device-id>.local` (the ID is 12 hex digits). The ID and the full host name are printed in the
  serial log at boot.
- `HomeSpan-Setup` is only the temporary setup access point, not the device's host name.

The OTA server uses the same host name. If you need exactly `RfSwitch.local`, call
`homeSpan.setHostNameSuffix("");` before `homeSpan.begin()`; with more than one device, the default ID suffix keeps
the host names unique.

### Flashing

1. Open `SmartRfSwitch.ino` in the Arduino IDE.
2. Select **ESP32C3 Dev Module**, the correct port, and the settings above.
3. Upload over USB. The first installation, and any change of the partition scheme, must be done over USB because the
   partition table is written over the serial connection.
4. Open the Serial Monitor at **115200** baud to see HomeSpan logs (optional).

Optional command-line build:

```bash
arduino-cli compile --fqbn "esp32:esp32:esp32c3:CDCOnBoot=cdc,CPUFreq=80,FlashMode=qio,FlashSize=4M,PartitionScheme=no_fs,UploadSpeed=921600" .
```

### OTA updates

OTA is enabled with `homeSpan.enableOTA()` in `setup()`, before `homeSpan.begin()`. The sketch uses the
**No FS 4MB (2MB APP x2)** partition scheme: two 2 MB application partitions, so OTA writes the inactive one while the
current firmware keeps running.

#### Updating over Wi-Fi

1. Power the device and make sure it is connected to the same network as your computer.
2. In the Arduino IDE, open **Tools → Port** and select the device's **network port**. It appears after the device
   joins Wi-Fi; it is not a serial port. The port is associated with the `RfSwitch-<device-id>` host name.
3. Upload the sketch. On the first OTA upload the IDE asks for the OTA password: **`homespan-ota`**. The IDE keeps the
   password in memory for the rest of the session.
4. The device reboots into the new firmware. Wi-Fi credentials and HomeKit pairing are preserved.

The first installation — and any change of the partition scheme — must be done over USB. OTA also requires the device
to be online; if Wi-Fi is unavailable, use USB.

#### Changing the OTA password

The default OTA password is **`homespan-ota`**. To change it in the sketch, pass a password to `enableOTA()` before
`homeSpan.begin()`:

```cpp
homeSpan.enableOTA("my-new-password");
```

The password must be 1–32 characters. HomeSpan hashes it before use, but the plaintext is still compiled into the
firmware; for a secret password, use the HomeSpan CLI `O` command, which stores only a hash in NVS. A password set in
the sketch takes precedence over the NVS value and does not change it. The default password is public — change it if
the switch is on a shared network.

#### Safety checks

With the default `safeLoad` enabled, HomeSpan rejects OTA images that are not HomeSpan sketches. After an OTA reboot,
the new sketch must also call `homeSpan.enableOTA()`; if it does not, the device rolls back to the previous firmware.
This sketch calls `enableOTA()`, so OTA updates work with these safety checks.

#### Rollback

The sketch includes `SpanRollback.h`, so an OTA image is not marked valid automatically. It stays `PENDING_VERIFY`
until `MarkOtaValid()` calls `homeSpan.markSketchOK()` from the polling callback, after the first `homeSpan.poll()`.

If the new firmware crashes before that point, the bootloader rolls back to the previous valid firmware on the next
reboot. USB uploads are not affected. Every firmware uploaded via OTA must include `SpanRollback.h` and call
`markSketchOK()`; otherwise the Arduino core validates it before `setup()` and rollback is not possible. Once the
sketch is marked valid, a later crash no longer rolls back.

### Pairing code

The default code is **631-45-322** (digits `63145322`), set with `homeSpan.setPairingCode("63145322")`.

- To change it permanently, edit that line and reflash.
- HomeSpan also allows changing the code at runtime. This sketch calls `setPairingCode()` on every boot, so the
  compiled-in code is restored after a reboot. For a permanent change, edit the sketch.
- During Wi-Fi setup, leave the pairing code field blank to keep the compiled-in code.

## First start and pairing

1. Flash the sketch and open the Serial Monitor at **115200**.
2. On the first boot, HomeSpan opens its own Wi-Fi access point for setup. The network name (`HomeSpan-Setup`) and
   password (`homespan`) are printed on the serial console.
3. Join that network from your phone. The setup page should open automatically; if it does not, open
   [http://192.168.4.1](http://192.168.4.1).
4. Select your **2.4 GHz** home network, enter its password, and leave the pairing code field blank to keep the
   compiled-in code. Save; the device reboots and joins your home Wi-Fi.
5. In the Home app, choose **+ → Add Accessory → More Options**, select **DroneTales RF Switching Lamp**, and
   enter the setup code **631-45-322** (digits `63145322`). Assign a room and a name.

The device needs a **2.4 GHz** network — the ESP32-C3 has no 5 GHz radio.

The button on GPIO9 is the HomeSpan service button. It is used for setup only: it can start Wi-Fi setup, delete the
HomeKit pairing, or reset the device. In command mode, short presses cycle through the menu; a ~3 s hold selects the
item. Menu item 3 starts Wi-Fi setup, item 4 deletes the HomeKit pairing data, and item 5 erases the Wi-Fi credentials.
A ~10 s hold performs a factory reset. See the [HomeSpan documentation](https://github.com/HomeSpan/HomeSpan) for the
exact gestures.

## Behaviour notes

- The firmware starts with the relay **off** and drives the control line low, so after a power cut the light stays off
  until someone switches it on.
- The state is not stored in NVS. HomeKit also starts from "off" after a reboot.
- OTA is enabled; the partition scheme is `No FS 4MB (2MB APP x2)`. The first installation and any partition-scheme
  change are done over USB. The default OTA password is `homespan-ota`.
- The pairing code is fixed in the sketch (`homeSpan.setPairingCode("63145322")`).
- The wall button toggles the ESP32 state. A new edge within 1 s of the previous one is ignored; lower
  `TIME_BETWEEN_PULSES` and reflash if you need faster repeated presses.
- If the Home app and the wall button ever disagree, press the wall button once: the firmware toggles its state and
  then drives the relay to match, so they come back in sync.
- The onboard LED on the ESP32-C3 SuperMini is connected between GPIO8 and + through a resistor, so it is
  active-low and shows the opposite of the HomeSpan status. The service-button LED is driven through the
  two-transistor stage and is not inverted; use it as the status indicator.

## Troubleshooting

- **The device does not appear in the Home app** — check the setup code and that the phone is on a 2.4 GHz network.
  Press the service button to reset the HomeKit pairing and try again.
- **The wall button does nothing** — check the SWITCH SIGNAL wire and that GPIO10 really sees the controller output.
  Remember that R3 must be removed, otherwise the controller keeps driving the transistor itself.
- **A quick second press is ignored** — the sketch ignores an edge within 1 s of the previous one. Wait a second, or
  lower `TIME_BETWEEN_PULSES` and reflash.
- **The light does not switch from the Home app** — check the RELAY SWITCH wire and the common ground at J2.
- **Nothing works at all after a reboot** — the ESP32 side needs its own isolated 5 V supply; the relay will not power
  it.
- **The onboard status LED is inverted** — expected: the ESP32-C3 SuperMini LED on GPIO8 is active-low. The
  service-button LED is driven through the transistor stage and is not inverted; watch that LED for HomeSpan status.
- **Serial output is empty** — `ESP CDC On Boot` must be enabled and the monitor speed must be 115200.
- **No OTA network port in the Arduino IDE** — the device must be connected to Wi-Fi and on the same subnet as the
  computer; wait a minute and check the serial log for `Starting OTA Server`.
- **OTA upload fails with an authentication error** — use the OTA password (default `homespan-ota`); if it was
  changed, use the new password, or connect USB and set a new one with the CLI `O` command.
- **OTA upload is rejected or the device rolls back** — the new sketch must be a HomeSpan sketch and must call
  `homeSpan.enableOTA()`; check that the partition scheme includes OTA.
- **OTA sketch does not fit** — the OTA app partition is 2 MB; the current firmware uses about 74% of it.
- **After OTA the device returns to the previous firmware** — the new image crashed before `markSketchOK()`, does not
  call `markSketchOK()`, or does not call `enableOTA()`; check the serial log and the new sketch.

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
pressed, and what to do next depends only on the ESP32's own state. A 1-second guard ignores bounce and noise; a second
press within that window is treated as one. That is what lets both the wall button and Apple Home drive the same relay
without stepping on each other.

## Project layout

```
.
├── SmartRfSwitch.ino   # firmware
├── README.md
├── LICENSE              # GPL-3.0
├── wiring/
│   ├── SmartRfSwitchWiring.png
│   └── SmartRfSwitch.fzz
├── 3d models/
│   ├── RfSwitchCase.stl
│   └── RfSwitchTopCase.stl
└── .github/
    ├── social-preview.png
    ├── FUNDING.yml
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

## See also

- [HomeSpan](https://github.com/HomeSpan/HomeSpan) — HomeKit implementation for ESP32
- [dronetales.net/rfswitch.htm](https://dronetales.net/rfswitch.htm) — project page
- [Telegram channel](https://t.me/drone_tales)

## License

This project is licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE).

Apple Home, HomeKit, HomePod, iPhone and iPad are trademarks of Apple Inc. This project is not affiliated with Apple.

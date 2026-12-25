# Wiring and Automatic 24V Relay Switching

![Wiring diagram](diagrams/04-wiring-diagram.png)

The diagram colors wires by function: **red = positive (+)**, **black = negative (-)**, **blue = speaker wires**, **purple = wall-power parts**. These are not the relay harness colors (see [Harness lead colors](#harness-lead-colors)).

Remove the battery and unplug wall power while wiring.

## How the automatic switching works

A 24V DC coil, SPDT, 5-pin relay sits inside the box, in the bottom drawer near the back. It replaces a manual battery/wall switch.

- **Wall power unplugged.** The relay coil is off, so the common terminal, **COM (pin 30)**, stays connected to the normally closed terminal, **NC (pin 87a)**. NC is fed by the battery adapter, so the speaker runs from the 18V battery at about 18-21V.
- **24V wall adapter plugged in.** The wall adapter powers the relay coil (**pin 86 +**, **pin 85 -**). The relay clicks, COM disconnects from NC and connects to the normally open terminal, **NO (pin 87)**, which is fed by the wall jack +. The speaker now runs from 24V wall power.
- **The battery is physically isolated.** While wall power is connected, the battery's + is disconnected from COM, so wall power cannot back-feed into the battery, and plugging in does not charge the battery. Charge the battery on its own charger.
- **Wall power unplugged again.** The coil turns off and COM springs back to NC (battery).
- **Switching mid-song.** Plugging in or unplugging while music plays makes a brief click as the relay switches, and the amp may restart.

Because the coil is powered only from the wall-jack side, it is energized only when the 24V adapter is plugged in. Keep wall power at 24V so the coil pulls in reliably, and keep the battery at 18V-20V nominal.

## Relay pinout

| Pin | Name | Connects to |
|---|---|---|
| 30 | COM (common) | 10A inline fuse, then the power button IN |
| 87 | NO (normally open) | DC jack + (24V wall power) |
| 87a | NC (normally closed) | Battery adapter + |
| 86 | Coil + | DC jack + (24V wall power) |
| 85 | Coil - | Common negative (-) bus |

"JD2914 24V 40A" is printed on the relay. Check the pin numbers printed on the relay before connecting.

### Harness lead colors

Colors on the relay listing image: **blue = 30**, **yellow = 87a**, **red = 87**, **white = 86**, **black = 85**. Always confirm against the pin numbers printed on the relay, because harness colors can vary.

## Connection list

| From | To | Notes |
|---|---|---|
| Battery adapter + | Relay NC (pin 87a) | Battery side |
| DC jack + | Relay NO (pin 87) **and** relay coil + (pin 86) | Wall side |
| DC jack - | Common - bus | |
| Relay coil - (pin 85) | Common - bus | |
| Relay COM (pin 30) | 10A inline fuse | Fuse is after the relay, so both sources are fused |
| 10A inline fuse | Power button IN | |
| Power button OUT | Amp +, voltmeter +, USB-C + | Switched + line |
| Button LED + | Switched + line | Ring LED lights when the speaker is on |
| Button LED - | Common - bus | |
| Battery adapter - | Common - bus | |
| Amp -, voltmeter -, USB-C - | Common - bus | |
| Amp L+ / L- | Left speaker + / - | Match + to + and - to - |
| Amp R+ / R- | Right speaker + / - | Match + to + and - to - |

## Fusing

- **10A inline fuse** on the relay COM output, before the power button. Both the battery and wall power pass through COM, so both sources are protected.
- **30A fuse** built into the battery adapter. It is too large to protect 18 AWG wire, which is why the 10A inline fuse is added.

## Common ground (star point)

All negatives join at one common negative bus: battery adapter -, wall jack -, relay coil -, amp -, voltmeter -, USB-C - and button LED -. Joining the negatives does not connect the positives together.

## Front-panel voltmeter and USB-C branch

The voltmeter and the USB-C socket are wired in parallel with the amp on the switched + line, after the power button, so they turn off with the speaker.

| Voltmeter reading | Meaning |
|---|---|
| About 18-21V | Running on the battery. A full charge reads near the top of that range and drops as the battery drains. |
| About 24V | Running on wall power. |

The USB-C socket charges a phone from either source. If the surface-mount USB-C + USB-A outlet is used instead of the round socket, wire its red lead to the switched + line and its black lead to the common - bus.

## Power button

The 16 mm latching button switches the + line: IN comes from the 10A fuse, OUT feeds the amp, voltmeter and USB-C. The ring LED connects LED + to the switched + line and LED - to the common - bus. Check the terminal markings on the button before connecting.

## Wire routing

- Speaker wires run down from the top tray through a grommet in the tray floor, behind the speakers, to the amp in the bottom drawer.
- Battery adapter wires enter through a grommet in the back wall next to the adapter.
- Fit a grommet anywhere a wire passes through steel, and crimp or solder every joint.

## Before first power-on: polarity and back-feed checks

1. **Center-positive check.** Confirm the 24V wall adapter is **center positive** by reading its label, and confirm the DC jack's center pin goes to the + wiring. Do not plug in until this is confirmed.
2. **Battery polarity.** Confirm the battery adapter + and - leads with a multimeter before connecting them.
3. **Short check.** With the battery removed and wall power unplugged, check with a multimeter that + and - are not shorted.
4. **Back-feed check.** Install the 10A fuse, click on a charged battery, turn the battery adapter switch on, and plug in the wall adapter. The relay should click and the voltmeter should read about 24V. With wall power plugged in, measure the battery adapter's battery contacts: they should read **0V**. Any voltage there means the relay wiring is wrong; unplug and correct it before continuing.
5. **Switch back.** Unplug the wall adapter. The relay clicks back and the voltmeter returns to about 18-21V.

Then pair Bluetooth and test both speakers and the volume, bass and treble knobs, as described in [BUILD_GUIDE.md](BUILD_GUIDE.md).

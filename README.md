# Mini Toolbox Bluetooth Speaker

A portable Bluetooth 5.0 stereo speaker built inside a **Harbor Freight U.S. GENERAL Mini Steel Toolbox** (11" x 6" x 6"). It runs on an **18V power-tool battery** (Ryobi ONE+ in the reference build) and switches **automatically** to a **24V wall adapter** through a 24V SPDT relay inside the box. The front panel has a voltmeter, a USB-C phone-charging port, a latching power button with a ring LED, and the amp's volume, bass and treble knobs. A folding handle goes on the lid, and a toggle latch on the front keeps the lid shut while the speaker is carried.

This repository is a complete, build-from-scratch guide: parts list, wiring, step-by-step assembly, dimensions, diagrams, and a printable 13-page PDF.

> **Status:** community build documentation. Several toolbox and part dimensions are not published by the manufacturers and come from builder or community measurements. Read [Before You Drill](#before-you-drill) before cutting anything.

## Preview

| Overview | Front panel | Wiring |
|---|---|---|
| ![Assembly overview](diagrams/01-overview.png) | ![Front panel drilling template](diagrams/02-front-panel.png) | ![Wiring diagram](diagrams/04-wiring-diagram.png) |

| Back panel | Speaker mounting | Handle and latch |
|---|---|---|
| ![Back panel layout](diagrams/03-back-panel.png) | ![Speaker mounting layout](diagrams/05-speaker-mounting.png) | ![Lid handle and front latch](diagrams/12-handle-and-latch.png) |

**Printable guide:** [docs/mini-toolbox-speaker-assembly-guide.pdf](docs/mini-toolbox-speaker-assembly-guide.pdf) (13 pages, US Letter).

## Start here

| Document | What it covers |
|---|---|
| [BOM.md](BOM.md) | Every part, with specs, links and approximate prices |
| [WIRING.md](WIRING.md) | Electrical connections and how the automatic 24V relay switching works |
| [BUILD_GUIDE.md](BUILD_GUIDE.md) | 13 assembly steps, in order, with tools |
| [DIMENSIONS.md](DIMENSIONS.md) | Verified specs, unofficial measurements, and a measure-on-arrival checklist |
| [Assembly guide PDF](docs/mini-toolbox-speaker-assembly-guide.pdf) | All of the above as printable pages with diagrams |

## Key features

- **Stereo Bluetooth 5.0 audio.** A ZK-1002T Bluetooth amplifier board drives two CT Sounds BIO-4-COX 4" coaxial speakers mounted face-up in the top tray, under the lid.
- **Two power sources.** An 18V Ryobi ONE+ battery slides onto an adapter on the back of the box, or a 24V wall adapter plugs into a DC jack on the back.
- **Automatic source switching.** A 24V SPDT relay inside the box runs the speaker from the battery until wall power is plugged in, then switches to wall power and physically disconnects the battery so it cannot be back-fed. No manual battery/wall switch is needed.
- **Front-panel voltmeter.** Shows roughly 18-21V on battery and about 24V on wall power, so a glance tells which source is in use and roughly how charged the battery is.
- **USB-C phone charging** from the front panel, on either power source.
- **Latching power button** with a ring LED that lights when the speaker is on.
- **Carry hardware.** A spring-loaded folding handle on top of the lid and a toggle latch on the front seam.

## Quick specs

| Item | Spec |
|---|---|
| Enclosure | U.S. GENERAL Mini Steel Toolbox, 11" x 6" x 6" outside (Harbor Freight item 72436, blue) |
| Speakers | 2 x CT Sounds BIO-4-COX 4" coaxial, facing up; 3.60" cutout, 3.96" flange, 1.70" mounting depth |
| Amplifier | ZK-1002T Bluetooth amp board, DC 12-24V, 112 x 70 x 20 mm |
| Battery power | Ryobi 18V ONE+ battery via a battery adapter with on/off switch and built-in 30A fuse (about 18-21V) |
| Wall power | 24V 6A adapter, 5.5 x 2.1 mm plug, center positive, into a DC-099 panel jack |
| Switching | QitinDasen 24V 40A SPDT 5-pin relay with socket and harness |
| Protection | 10A inline fuse after the relay, plus the adapter's 30A fuse |
| Front panel | 29 mm voltmeter, USB-C socket, 16 mm latching ring-LED button, 3 amp knob shafts |
| Handle / latch | Piutouyar 4.9" folding handle on the lid; Zorfeter toggle latch on the front seam |

## Cost overview

Approximate reference prices as of December 2026. Prices change, and multi-packs include spares.

| Group | Approximate cost |
|---|---|
| Core parts, not including the toolbox | $230.59 |
| Core parts, including the $16.99 toolbox | **$247.58** |
| Same build with the surface-mount USB outlet instead of the round USB-C socket | about $241.58 |
| Optional tools if not already owned (3-5/8" hole saw, step drill bit) | $21.48 |

See [BOM.md](BOM.md) for the itemized list.

## Before You Drill

- **Measure on arrival.** Do not cut from the drawings alone. Several dimensions are **not published** by the manufacturer or seller and must be measured on the actual parts: the drawer front width and height, the amp knob shaft spacing and shaft diameter, the USB-C socket cutout, the speaker bolt pattern, the speaker grille height, and the handle and latch hole spacing.
- **Some box dimensions are unofficial.** The top tray depth (1/2"), lid depth (5/8"), lid lip width (3/8"), top interior (10-3/4" x 5-3/4"), lid opening (10-1/8" x 5-1/4") and drawer sizes come from builder and community measurements, not from Harbor Freight. Toolboxes can vary by production batch, so confirm them on the box in hand.
- **Check lid clearance first.** There is only about 1-1/8" between the top tray floor and the inside of the closed lid, and the grille height is not listed. Set a speaker with its grille on the tray and close the lid slowly before cutting.
- **Electrical safety.** Remove the battery and unplug wall power while wiring. Check polarity with a multimeter before the first power-on, and confirm that no wall-adapter voltage appears on the battery adapter's contacts while wall power is connected. See [WIRING.md](WIRING.md).
- **Cutting steel.** Wear eye protection and gloves, clamp the work, and deburr every cut edge. Paint bare steel edges so they do not rust.
- **Adhesive.** Apply spray contact adhesive in a ventilated area and follow the label.

## Using a different 18V battery brand

The reference build uses a Ryobi ONE+ battery adapter, but the adapter can be swapped for a DeWalt, Milwaukee or Makita 18V-20V battery adapter. The ZK-1002T amp, the voltmeter, the USB-C socket and the 24V relay all work across the 12V-24V range. Two conditions matter:

1. The battery must be **18V-20V nominal**, so its voltage stays below the wall supply.
2. Wall power must be **24V**, so plugging it in reliably energizes the 24V relay coil and the speaker switches over automatically.

Check the replacement adapter's mounting footprint, output wiring and fuse, and confirm center-positive polarity, before drilling the back panel.

## Repository layout

```
.
├── README.md
├── BOM.md
├── WIRING.md
├── BUILD_GUIDE.md
├── DIMENSIONS.md
├── LICENSE
├── diagrams/      PNG pages from the assembly guide
└── docs/          printable 13-page assembly guide (PDF)
```

## Contributing

Corrections, measured dimensions, build photos and improvements are welcome through issues and pull requests. If a measurement on a real part differs from one listed here, please include the part and how it was measured.

## License

Released under the [MIT License](LICENSE). Product names and trademarks belong to their respective owners; links to retailers are references only and are not endorsements.

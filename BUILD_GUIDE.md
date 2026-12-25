# Build Guide

Step-by-step assembly in 13 steps, matching the [printable assembly guide](docs/mini-toolbox-speaker-assembly-guide.pdf). Read [Before You Drill in the README](README.md#before-you-drill) and the [measure-on-arrival checklist](DIMENSIONS.md#measure-on-arrival-checklist) first.

Wear eye protection. Clamp the work. Deburr every cut edge.

## Tools

- Eye protection, gloves, clamps, pencil or marker, tape measure, center punch.
- Drill, and a step drill bit that reaches at least 30 mm (1-3/16"). A 1/4" to 1-3/8" step bit covers every panel hole here.
- 3-5/8" hole saw with arbor, for the 3.60" speaker cutouts. Pilot drill sized for the arbor.
- Small drill bits: one sized for the hole-saw pilot, and one for M4 clearance holes. CT Sounds does not list the M4 clearance size; match the speaker's own holes.
- Deburring tool or file, cutoff wheel or nibbler for the top drawer bottom, touch-up paint for bare steel edges.
- Screwdrivers, wrenches for the panel nuts, wire stripper, crimper for female spades, multimeter. Soldering iron if the DC jack has solder lugs.
- Spray contact adhesive, scissors or utility knife for the lid liner.

## Step 1: Check the parts and test-fit before cutting

![Assembly overview](diagrams/01-overview.png)

- Unpack everything and compare it with [BOM.md](BOM.md). Measure the parts marked "not listed" in [DIMENSIONS.md](DIMENSIONS.md): amp knob shaft spacing and diameter, drawer front width and height, and the depth behind each panel part.
- Set one speaker, with its grille, on the top tray and close the lid slowly. There is only about 1-1/8" from the tray floor to the inside of the closed lid (1/2" tray + 5/8" lid, both unofficial), and the grille height is not listed. If the grille touches the lid, stop and decide before cutting.

## Step 2: Plan the top drawer

- The speaker magnets need 1.70" below the tray floor. The top drawer is 1-3/8" tall, or 1.125" in the same community post's table (both unofficial).
- Decide: cut out the top drawer bottom and keep its front as a dummy face (trim), or fix the drawer shut.

## Step 3: Cut the speaker holes in the top tray

![Speaker mounting layout](diagrams/05-speaker-mounting.png)

![Speaker mounting steps](diagrams/07-speaker-mounting-steps.png)

- Follow the layout on the diagram. Mark the centers 5.375" apart, each 2.6875" from the nearer interior side, centered front to back.
- Center-punch, drill pilots, and cut with the 3-5/8" hole saw (3-5/8" = 3.625", which is 0.025" larger than the 3.60" cutout). A nibbler or step bit can also open the hole to 3.60". Clamp the tray.

## Step 4: Cut out the top drawer bottom, then deburr and paint

![Speaker cross-section](diagrams/06-speaker-cross-section.png)

- Cut out the top drawer bottom if that option was chosen in step 2. Keep the drawer front as trim.
- Deburr every cut edge, top and bottom. Paint bare steel edges with touch-up paint so they do not rust.

## Step 5: Mount the speakers

- Drop each speaker in and check that the flange sits flat. Mark the bolt holes from the speaker, because the bolt pattern is not listed. Drill them, add the optional foam gasket, and bolt with M4 bolts, washers and nylock nuts.
- Drill the wire hole between the speakers toward the back, fit a grommet, and run the speaker wires down through it. Do not fit the grilles yet.

## Step 6: Drill the front panel (bottom drawer front)

![Front panel drilling template](diagrams/02-front-panel.png)

- On the bottom drawer front, mark the voltmeter (29 mm) and button (16 mm) holes.
- **USB-C, option A (round socket):** the cutout diameter is not listed, typically about 28-30 mm, similar to the 29 mm voltmeter. Measure the socket, then mark that hole.
- **USB-C, option B (surface-mount outlet):** no large cutout is needed. Mark the two mounting screw holes from the outlet and a small hole for its wires.
- Hold the amp behind the front and mark its three knob shafts.
- Center-punch, drill a small pilot, then open each hole with the step bit to its size. Deburr and paint the edges.
- Suggested centers from the left edge of the 11" front, if the drawer front is the full width: voltmeter 1.55", knob group 4.25", button 6.95", USB-C 9.25". These are a suggested layout, not a measured spec. If the drawer front is narrower, center the whole row on the drawer front. Center the row vertically on the drawer front height, which is not listed.

## Step 7: Drill the back panel

![Back panel layout](diagrams/03-back-panel.png)

- Hold the battery adapter on the back and mark its 3 mounting holes. Drill the wire hole next to it and fit a grommet.
- Drill the single **11 mm DC jack hole** low on the back. There is no switch hole: a 24V relay inside the box does the battery/wall switching.
- Deburr and paint.

## Step 8: Mount the front controls and the amp

- Install the voltmeter, button and USB-C socket in the bottom drawer front with their nuts.
- Set the amp in the bottom drawer, lying flat, and slide its knob shafts through the front. Secure it so it cannot slide back off the shafts. The mounting method for the board is not listed; use standoffs or a small bracket, and keep metal away from the board's underside.
- Check that the drawer can still close with the panel parts installed, and that they clear the amp.

## Step 9: Mount the battery adapter, the DC jack and the 24V relay

- Screw the battery adapter to the outside of the back. Use short screws so the tips do not stick into the drawer space. Click a battery on and check that it latches fully; one buyer review says the battery did not go all the way in and clip after mounting with the supplied screws.
- Install the DC jack (11 mm hole) on the back.
- Mount the 24V SPDT relay socket inside the box, in the bottom drawer near the back, using its metal bracket and one screw through the bracket's 6 mm hole. Leave the relay unplugged from its socket until the wiring is checked.

## Step 10: Wire it

![Wiring diagram](diagrams/04-wiring-diagram.png)

Full details are in [WIRING.md](WIRING.md). Remove the battery and unplug wall power while wiring.

- Battery adapter + to relay NC (pin 87a).
- DC jack + to relay NO (pin 87) and to relay coil + (pin 86).
- Relay coil - (pin 85), DC jack -, battery adapter -, and all other negatives to the common - bus.
- Relay COM (pin 30) to the 10A fuse, then the fuse to button IN. Button OUT to amp +, voltmeter + and USB-C +.
- LED + goes to the switched + line, LED - to the common - bus.
- Amp L+ / L- to the left speaker, R+ / R- to the right speaker, matching + to + and - to -.
- Use grommets wherever a wire passes through steel, and crimp or solder every joint.
- Check the pin numbers printed on the relay before connecting; harness lead colors can vary.

## Step 11: Bench-test with the lid open

- Check with a multimeter that + and - are not shorted, and confirm the wall adapter is center positive from its label.
- Put in the 10A fuse, click on a charged battery, turn the adapter switch on, and press the button.
- The voltmeter should read about 18-21V on the battery. Pair Bluetooth and play music. Check both speakers, and the volume, bass and treble knobs.
- Plug in the 24V wall adapter: the relay clicks, and the voltmeter should read about 24V. With wall power plugged in, check that the battery adapter's battery contacts read 0V. Unplug it: the relay clicks back, and the voltmeter returns to about 18-21V.

## Step 12: Finish: grilles and lid liner

- Fit the speaker grilles and close the lid slowly to confirm it clears them.
- Cut the black faux leather to the inside of the lid. Spray contact adhesive on the lid and the liner, let it tack, then press the liner in place. Work in a ventilated area and follow the adhesive label.
- Optionally, add a custom badge or logo to the liner.

## Step 13: Fit the lid handle and the front latch, then load-test

![Lid handle and front latch](diagrams/12-handle-and-latch.png)

**Handle**

- Center the Piutouyar folding handle on top of the lid, both left to right and front to back. Mark its mounting holes from the handle, because the hole spacing is not listed. Center-punch, drill and deburr.
- Bolt it with M4 bolts. Inside the thin sheet-metal lid, back each bolt with a wide flat washer (or a thin metal backing strip) and an M4 nylock nut, so the lid steel does not flex or tear under the weight of the speakers and battery.
- Close the lid slowly and check that the bolts, washers and nuts inside the lid do not touch the speaker grilles. The grille height is not listed, so check this on the actual parts.

**Latch**

- Center the Zorfeter toggle latch on the front seam between the lid lip and the upper box, so the lid stays locked shut when the box is carried by the top handle.
- Before drilling, hold the latch in place and check that the clasp clears the top drawer trim and front. Mark the mounting holes from the latch, drill, and fasten it.
- Reviewers of this latch say the supplied screws strip easily. Use care when driving them, or use suitable replacement screws.

**Final power-on and load-lift test**

- Power on again and confirm audio, the voltmeter reading, and automatic switching between battery and wall power.
- Load the box with the speakers and battery, close and latch the lid, and test-lift it by the handle before final button-up to confirm the latch holds the lid shut.

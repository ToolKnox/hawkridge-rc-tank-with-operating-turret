# 3D Printed ESP32 RC Tank with Adjustable Suspension and Blaster

![Photo of the printed tracked RC tank with its blaster on the deck, next to the printed handset with two joysticks and a 20x4 display](images/cover.jpg)

A large tracked RC tank (440 x 310 mm) that you print in PETG with TPU treads. Two 775 motors drive the tracks through printed herringbone gearboxes and planetary sprockets. Four small motorised actuators raise, lower and tilt the body, and an MPU-6050 levels it automatically when it stands still. WS2812 running lights, headlights, motor stall detection and a low-battery stop are built in. An optional flywheel blaster on the deck fires light printed pellets from a 16-shot drum. Two ESP32 boards run the tank, and a third ESP32 in a printed handset with two joysticks and a 20x4 display drives it over ESP-NOW and shows battery, link and ammunition status.

Remix of [3D Printed DIY Remote Controlled Tank With Operational Gun](https://www.instructables.com/3D-Printed-DIY-Remote-Controlled-Tank-With-Operati/) by TRDB (Thomas Boehm), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The 142 print files (STEP, named by subassembly) are in `print-files/`. The files attached to the original Instructable are in `source/upstream/`: the STEP files, the three sketches (`Primary_withcomments.ino`, `Secondary_withcomments.ino`, `RC_withcomments.ino`) and the two pin lists in `files/`, and the author's step photos in `images/`.

This is a big tracked vehicle: 440 mm long and 310 mm wide. Two 775 motors drive the tracks through printed herringbone gearboxes (9:1) and planetary gearboxes inside the sprockets (4:1). Four chain wheel units carry the body on springs, and each one hangs from a small motorised linear actuator, so the tank can raise, lower and tilt its body by about 1.5 to 5 cm. An MPU-6050 lets it level itself when it stands still. A flywheel blaster on the deck fires light printed pellets from a 16-shot drum; you can leave it off and print the plain top cover instead.

Three ESP32 boards do the work. The primary ESP32 in the tank receives the handset over ESP-NOW, drives the tracks, lights, fans and blaster, and watches battery voltage and track speed. The secondary ESP32 runs the four height actuators and the levelling. The third ESP32 sits in a printed handset with two joysticks, a 20x4 LCD, a menu knob, a ride-height knob and two switches. The sketches are by the original designer and are shared with the article.

Plan for a long build: about 5 kg of prints, a lot of hand wiring on prototype board, and calibration of the actuators.

### What you need

- A 3D printer with at least a 200 x 200 mm bed (the largest parts, the top frame and base frame, are 200 mm long). PETG for the rigid parts, TPU for the treads and the blaster belt.
- A soldering iron with a heat-set insert tip, a multimeter, metric hex keys, an M3 hand tap, a hacksaw and a file.
- A computer with the Arduino IDE 2 and three USB data cables for the ESP32 boards.
- A LiPo balance charger. Charge LiPo packs on a fireproof surface and never leave them charging alone.
- Every part in the Bill of Material. All screws are M3 except four M4 x 10 for the drive motors.

The print files are STEP files (no STL is published for this design). Most slicers open STEP directly (PrusaSlicer, OrcaSlicer, Bambu Studio and Cura with its STEP reader). Each file name starts with its subassembly: 01 Body, 02 Front-rear, 03 Actuator, 04 Electronics, 05 Chain wheel, 06 Sprocket, 07 Track, 08 Blaster, 09 Remote.

### Safety first

- The 775 motors can pull more than 50 A if they stall. Use the wire sizes in this guide, keep the 60 A fuse next to the batteries and switch the tank with the MOSFET switch, never by plugging in a pack with the motors connected to a driver that is already powered.
- The two LiPo packs run in parallel. Charge both to the same voltage before you connect them together, or a large current flows from one pack into the other.
- Every time you flash, calibrate or test new code, put the tank on a box so the tracks hang free, or take the tracks off. An unexpected start can throw the tank off a bench.
- The blaster fires light printed pellets a few metres. Never aim it at people or animals, wear safety glasses while you test it, and keep the arm switch off when you power up. Leave the blaster off if children will use the tank.

### 1. Flash and bench-test the three ESP32 boards first

Do this before any printing, so you know your boards, libraries and radio link work.

1. Install the Arduino IDE 2. In Boards Manager install **esp32 by Espressif Systems version 2.0.17**. The sketches use the 2.x PWM functions (`ledcSetup` and `ledcAttachPin`), which version 3 removed, so newer versions do not compile them.
2. In Library Manager install: **Adafruit NeoPixel**, **Adafruit MPU6050** (accept Adafruit Unified Sensor and Adafruit BusIO when asked) and **LiquidCrystal I2C** by Frank de Brabander.
3. Select the board **ESP32 Dev Module** for all three boards.
4. Find the MAC address of the board you will use as the primary and of the handset board. Upload any small sketch that runs `WiFi.mode(WIFI_STA); Serial.println(WiFi.macAddress());` in `setup()` and read the address in the Serial Monitor at 115200 baud. Label the boards.
5. Open `Primary_withcomments.ino` and enter the handset MAC in `broadcastAddress` (line 107, six bytes such as `0x24, 0x6F, ...`). Open `RC_withcomments.ino` and enter the primary MAC in its `broadcastAddress` (line 172). The published files have zeros there.
6. Upload `Primary_withcomments.ino` to the primary board, `Secondary_withcomments.ino` to the secondary board and `RC_withcomments.ino` to the handset board.
7. Pick the primary board with care: some ESP32 boards have a much weaker radio than others. Test the link range with two or three boards and keep the best one as the primary. The secondary board does not use the radio.

The sketches are in the GitHub repository under the source folder, together with the two pin lists (`Pin list.pdf` and `RC pin list.pdf`).

### 2. Print the parts

All parts print in PETG except the treads and the blaster belt (TPU). Print the track links with their bottom side up; they need no supports. One link takes just under an hour, and the tank needs 94 of them, so start the tracks early.

Print quantities from the original article:

| Subassembly | What to print |
|---|---|
| 01 Body | One of each file; top frame and side cover twice. |
| 02 Front-rear | The gearbox, idler, cover and gear files for the front and the rear. The outer frame, top cover and centre cover have separate front and back files; all other files twice. Headlight parts and the motor driver holder once. |
| 03 Actuator | Four sets. Rack and upper frame: two left and two right. All other actuator files four times. |
| 04 Electronics | One of each carrier. Component PCB spacer three times, motor driver spacer four times. |
| 05 Chain wheel | Four chain wheel units. Each unit has two lower chain wheels and one upper chain wheel (inside and outside halves). |
| 06 Sprocket | Four sprockets. Three planets, three planet spacers and six bearing spacers per sprocket. |
| 07 Track | 94 links: chain screwside, chain nutside and link pin in PETG, tread screwside and tread nutside in TPU. |
| 08 Blaster | Acceleration wheel, belt idler, drum frame inserts and drum frames twice; drum back spacer and motor spacer four times; all others once; belt in TPU. |
| 09 Remote | One of each file. |

Without the blaster, print `08 Blaster - top cover (no weapon).step` and `08 Blaster - text insert (no weapon).step` instead of the blaster files.

### 3. Cut list

Cut the 6 mm aluminium round bar with a hacksaw and file the ends square and smooth.

| Length | Pieces | Where | Note |
|---|---|---|---|
| 116 mm | 2 | Gearbox axles (front and rear) | Through the gear centres |
| 49 mm | 2 | Gearbox axles (front and rear) | Through the gear centres |
| 112 mm | 8 | Actuator guide rods (2 per actuator) | Up to 2 mm short is fine, never longer |
| 102 mm | 8 | Chain wheel units, inner bars (2 per unit) | Tap M3 into both ends |
| 63 mm | 8 | Chain wheel units, outer bars (2 per unit) | |
| 48 mm | 1 | Blaster drum axle | |

That is about 2.6 m of bar, and it fits exactly into ten 300 mm rods: eight rods give 112 + 102 + 63 mm each, one rod gives 116 + 116 + 49 mm, and the last gives 49 + 48 mm. Tap the 102 mm bars with the M3 tap about 8 mm deep at each end, using a drop of oil and backing the tap out often.

Cut each of the four lead screws to 96 mm. Cut a little long first; the screw is clamped between two bearings, so try it in place and file it shorter until it turns freely without end play. File one end of each lead screw to a D shape for the 24-tooth gear, and file a flat on each actuator potentiometer shaft.

### 4. Build the body

1. Melt the heat-set inserts into all body parts that have insert holes (28 in the body).
2. Screw the base plates, front and back plates, side frames and top frames together with M3 x 12 screws and M3 nuts as the renders show. Fit the four 608 bearings.
3. The battery cover has one pocket per pack, 160.5 x 45.5 mm and 24 mm high up to the base-frame ribs, so each 3S XT60 pack can be at most 160 x 45 x 24 mm. A 5200 mAh pack of 136 x 43 x 22 mm fits (the original build used 5000 mAh packs of 160 x 45 x 23 mm); most 3S hard cases are 25 mm or thicker and do not. Closing the battery cover clamps the packs in place. Check your packs fit before you go on.

### 5. Build the front and rear gearboxes

Do the gearboxes first, then the covers.

1. Put hex nuts and 608 bearings into the outer and inner gearbox frames. A strip of tape over the nut pockets stops the nuts falling out.
2. Push the axle spacers into the bearings and slide the gears onto the aluminium axles. Put the long 34-tooth gear in the inner frame, push the sensor wheel onto its axle and lock the 34-tooth gear with two M3 x 6 set screws.
3. Mount the 775 motor with two M4 x 10 screws. Put an insert and its screw into the 8-tooth motor gear, mount it on the flange coupler and push the coupler onto the motor shaft. Fit the 36/17-tooth gear between the motor gear and the 34-tooth gear.
4. Close the gearbox with the outer frame and fix it to the body with four M3 x 50 screws. Grease the gears. Replace the coupler grub screws with M3 x 4 screws: they hold better and do not work loose.
5. Fit the idler side frames with four M3 x 50 screws.
6. Mount the slotted optical sensor on the gearbox bottom cover (two M3 x 12), join the gearbox and idler bottom covers (two M3 x 10) and fix them to the frames (eight M3 x 6). Centre the sensor wheel in the sensor slot and lock it with two set screws.
7. Cut two 11-LED pieces from the WS2812B strip. Solder long leads so they reach the electronics bay, press each piece into the groove of a centre cover and mount the covers (two M3 x 10 each).
8. Fit the side covers (four M3 x 12 each) and the 40 mm fans in the top covers.
9. Headlights (front only): screw each E10 LED into its socket, press the socket into the headlight barrel (socket up to 15 mm across, bulb head up to 13 mm: the barrel bore is 15 mm at the back and 13 mm at the front), close it with the back cover (one M3 x 8) and lead the wires out through the bottom opening so they stay clear of the sensor wheel.
10. Wire and mount the MDD3A blaster driver in the front and the DIY driver in the rear (see Wiring), then close the front with eight M3 x 6 from the top and two M3 x 12 from the front. Mount the rocker power switch in the back frame on the idler side. Leave the back cover open for now.

### 6. Build the four height actuators

There is a left and a right actuator; you need two of each.

1. Press two LM6UU bearings into each bearing pocket of the carrier (two per rod, stacked) and screw the upper carrier parts on.
2. Fit the rack on the correct side: on a left actuator the rack is on the right, on a right actuator on the left.
3. Fix the brass nut to the carrier and thread the lead screw in. Push the two 112 mm guide rods through the bearings.
4. Put an N20 motor into its holder in the body and press the 16-tooth gear onto its shaft. Push the 24-tooth gear onto the D-shaped end of the lead screw and set the lead screw and its spacer in place.
5. Fit the 608 and 605 bearings, lay the upper frame on top and tighten its three screws.
6. Solder three wires to a potentiometer, mount it in the pinion holder (the holder was drawn for a 20 mm Omeg PC20BU; a 16 mm WH148 pot from the parts list sits loose in the seat, so centre its shaft in the 10 mm hole, use the nut with a large washer and fix the body with a few drops of hot glue) and press the 38-tooth pinion onto its shaft. Put two M3 nuts in the groove under the holder, place it in the body and pull the wires into the electronics bay.
7. Set the actuator to the middle of its travel (31 mm free above and below) and the potentiometer to the middle of its rotation. Push the pinion holder sideways against the rack until the backlash is gone, then tighten the screws from below. The full travel turns the potentiometer about half a turn, inside its 270 degree range.

The actuator moves up to lower the body and down to raise it.

### 7. Build the four chain wheel units

1. Build the chain wheels: 608 bearings between inner and outer halves, joined through the hubs of the lower wheels and the upper tensioner wheel.
2. Join the chain wheel carrier to the lower wheel hubs and fix it to the suspension bracket.
3. Push the bars through the body connector. Fix the 63 mm outer bars now; leave the 102 mm inner bars loose.
4. Slide the springs onto the bars and set the chain wheels on them. Fit the spring end stops on the inner bars so the suspension extends 20 mm at most, then tighten the inner bars. Use only one end stop at the upper tensioner wheel so the bar cannot touch the track.

### 8. Build the four sprockets

1. Screw the outer and inner gear rings and the tooth ring together (four M3 x 25 and four nuts). Melt eight inserts into the gear rings and screw on the inner cap (four M3 x 8).
2. Push three M3 x 35 screws through the outer planet carrier, with a 605 bearing and two bearing spacers on each, and fit the carrier into the sprocket so the bearings run in the slot.
3. Press a 605 bearing into each side of the three planets with the planet spacer between them. Put three M3 x 50 screws through the carrier and slide the planets on (deeper bearing side outwards).
4. Fit the inner planet carrier, add three nuts and tighten the M3 x 35 screws.
5. Grease the gears, push the sprocket onto the sun gear sticking out of the body and fix it with the three M3 x 50 screws. Do not overtighten them: it adds a lot of friction. The outer cap is optional (four M3 x 8).

Only two sprockets are driven; the others are identical spares.

### 9. Build the tracks

Join the links with one M3 x 22 screw and one nut each; the printed pin forms the joint and the screw only holds it. Do not overtighten. Slide the TPU treads into their grooves. Each side takes 47 links. Fit the tracks over the sprockets and chain wheels.

### 10. Build the blaster (optional)

1. Mount the two 385 flywheel motors in their clamps on the base plate and fit the TPU belt with its idler.
2. Fix the drum insert on the 48 mm bar, put it between the two drum halves and screw them together. Build the drum frames with the 605 bearings and inserts and close them around the drum. The drum frame spacers must match the gap between the frames: file them if the drum binds.
3. Mount the drum on the base plate and thread the belt through it. Fit the limit switch and the drum motor; use the slots so the drum gear meshes with little backlash and every drum pin clicks the switch.
4. Build the belt pulley axle with the 683 bearings, fit the belt and tension it with the slots until the pulley no longer slips.
5. Load the pellets by pushing them into the drum and turning the belt pulley with a hex key, then tell the handset the drum is full (Reload in the blaster menu).

### 11. Wiring

The tank electronics are hand-wired on prototype board; the original designer milled his own boards but did not share them. The printed carriers have mounting holes for his boards, so drill your prototype boards to match the carriers.

#### Power

| From | To | Wire |
|---|---|---|
| Battery plus (both packs in parallel) | Plus inputs of the drivers and buck converters | 12 AWG |
| Battery minus | 60 A fuse, then IRFP7430 source | 12 AWG |
| IRFP7430 drain | Minus inputs of the drivers and buck converters | 12 AWG |
| IRFP7430 gate | 68 kOhm to source; 22 kOhm through the rocker switch to battery plus | 24 AWG |
| MDD20A outputs | 775 track motors | 14 AWG |

The IRFP7430 is a low-side switch: with the rocker closed the divider puts about 9 V on the gate and the tank switches on; with it open the 68 kOhm resistor pulls the gate down. Use 47k + 22k in series if you have no 68k. Bolt the MOSFET to its heatsink.

Set each LM2596 output with the multimeter before you connect anything to it. The 6 V rail feeds the headlights; the 5 V rail feeds the LED strips, fans, the 5 V side of the level converters and the L293D logic supply; the 3.3 V rail feeds the ESP32 boards and sensors. The DIY blaster driver switches the 12 V N20 helper motors straight from the battery rail, and the L293D motor supply pin takes the battery rail for the 12 V actuator motors.

#### Primary ESP32 (tank)

| GPIO | Connection |
|---|---|
| 32 / 33 | Left track motor DIR / PWM (MDD20A) |
| 25 / 26 | Right track motor DIR / PWM (MDD20A) |
| 34 | Left speed sensor |
| 22 | Right speed sensor |
| 27 | Flywheel motors PWM (MDD3A, both channels) |
| 15 | Belt motor (DIY driver channel 1) |
| 21 | Drum motor (DIY driver channel 2) |
| 13 | Belt sensor (slotted optical sensor) |
| 14 | Drum limit switch (to ground) |
| 18 | Fans (IRLZ44N gate) |
| 19 | Headlights (IRLZ44N gate) |
| 23 | WS2812B data (through 470 Ohm) |
| 35 | Battery voltage divider (100k to battery, 22k to ground) |
| 16 / 17 | Serial link to secondary GPIO 17 / 16 |

The pin list PDF names GPIO 15 the drum motor and GPIO 21 the belt motor; the sketch (lines 35 and 36) uses 15 for the belt (fire) and 21 for the drum (reload). Wire it as the table shows, which follows the sketch. Add a 10 kOhm pull-down from each MDD20A and MDD3A PWM input to ground, or the motors twitch while the ESP32 boots. The MDD3A direction inputs go to ground (the flywheels only spin one way). The two LED strip pieces are wired in series.

#### Secondary ESP32 (tank)

| GPIO | Connection |
|---|---|
| 18 / 19 | Left front actuator (L293D inputs) |
| 26 / 25 | Left back actuator |
| 15 / 14 | Right front actuator |
| 23 / 4 | Right back actuator |
| 34 / 35 | Left front / left back potentiometer |
| 32 / 33 | Right front / right back potentiometer |
| 21 / 22 | MPU-6050 SDA / SCL |

The actuator signals pass through the logic level converters (3.3 V to 5 V) before the L293D inputs. The L293D enable pins go straight to 5 V, and each motor uses two PWM inputs. The potentiometers run between 3.3 V and ground with the wiper to the ESP32.

#### DIY driver for the blaster helper motors

Each of the two channels is an IRLZ44N MOSFET switching the motor to ground: 1 kOhm from the ESP32 pin to the gate, 22 kOhm from gate to ground, and a 1N5819 diode across the motor. Add a 100 uF capacitor across the motor supply. The same MOSFET circuit switches the fans (with a diode) and the headlights.

#### Handset

| GPIO | Connection |
|---|---|
| 32 / 33 | Left joystick left-right / front-back |
| 34 / 35 | Right joystick left-right / front-back |
| 27 / 14 | Left / right joystick button |
| 25 / 26 | Left switch (blaster arm) / right switch (fast and slow mode) |
| 18 / 19 / 23 | Encoder CLK / DT / button |
| 36 | Ride-height potentiometer |
| 39 | Battery divider (47k to battery, 22k to ground) |
| 21 / 22 | LCD SDA / SCL through the level converter |

The RC pin list PDF swaps the two joystick buttons (14 left, 27 right); the table follows the sketch (lines 24 and 25). Switches and buttons connect to ground; the sketch uses the internal pull-ups. Six NiMH AA cells in series feed two LM2596 modules (5 V for the LCD, 3.3 V for the rest). Use NiMH cells only: six alkaline cells give 9 V and fool the low-battery check. If your LCD stays blank, check its I2C address: the sketch expects 0x27.

### 12. Calibrate

The ESP32 analog inputs differ from board to board, so the sketches contain numbers measured on the designer's boards. Replace them with your own.

#### Battery voltage

1. Power the tank from a bench supply or the packs and measure the battery voltage with the multimeter.
2. Print the raw reading of GPIO 35 on the primary (the sketch sends `vbat/100` to the handset) for three or four voltages between 10.5 and 12.6 V.
3. Fit a straight line through voltage against reading / 4095 and put it into `RC_withcomments.ino` line 570 (`voltage = 18.3682*voltage+0.923244`).
4. Set the low-battery threshold in `Primary_withcomments.ino` line 365 (2247, about 11.0 V on the designer's board) to your reading at 11.0 V.

Do the same for the handset battery (line 346 of the RC sketch, a curve fitted between 6.3 and 8.5 V).

#### Height actuators

Each actuator has its own curve in `Secondary_withcomments.ino` lines 385 to 388. Each one turns the averaged reading (0 to 1) into the carriage height in millimetres.

1. With the tracks off the ground, drive one actuator in small steps and at each step write down the averaged reading (print `HLFv` and the others before the curve lines) and the height of the carriage above the bottom, measured with a caliper.
2. Cover the whole travel used by the sketch (about 15 to 55 mm).
3. Fit a fourth-order curve through height against reading, for example with a spreadsheet trendline, and put the coefficients into that actuator's line.
4. Repeat for all four. Check that each actuator stops between the limits in the sketch (16 and 54 mm) before you put the tracks back on.

There are no limit switches on the actuators: wrong curves can drive a carriage into its end stop. Test with the tracks off.

### 13. First drive

1. Switch on the handset with the blaster switch off. It waits for the tank ("Waiting for Cxn").
2. Switch on the tank. The fans spin up briefly, the running lights start and the handset shows "Connection ready".
3. With the tank on a box, check that each track turns the right way for each stick direction. If one runs backwards, swap its motor wires or change the direction in the sketch. Check the actuators the same way.
4. Put the tank on the floor and drive slowly in slow mode first.

If the handset is switched off or out of range, the tank stops and blinks its LEDs red. Motor stall or a broken gearbox shows as a motor error on the handset. A low battery stops the tank.

### 14. Blaster setup

Set the belt and drum motor speeds and the sensor positions so the belt moves one pellet per shot and the drum turns one slot every two shots. If the belt or drum jams, switch the arm switch off, clear the jam with the tank switched off, and reload from the blaster menu. The ammunition count is stored in flash and survives a restart.

### Troubleshooting

| Problem | Check |
|---|---|
| Sketch does not compile, ledcSetup not declared | You are on esp32 core 3.x. Install 2.0.17. |
| Handset never connects | MAC addresses swapped or mistyped; both boards in station mode; try a primary board with a better radio. |
| Tracks twitch at power-up | 10 kOhm pull-downs missing on the MDD20A PWM inputs. |
| Track stops and shows motor error | Sensor wheel off-centre in the optical sensor, or a gearbox is jammed. |
| Body does not level or overshoots | Actuator curves not calibrated; potentiometer pinion slipping; level converter not powered. |
| Actuator cannot lift the tank | Wrong lead screw (use 2 mm lead), N20 faster than 300 rpm, or the lead screw clamped too tight. |
| Pellets jam | Flywheel speed too low (keep the force above the minimum), belt tension, drum switch position. |
| LCD blank | Contrast trimmer on the backpack, I2C address 0x27, 5 V on the level converter. |
| Low-battery error at once | Battery voltage calibration not done (section 12). |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-rc-tank-with-operating-turret/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=rc-tank-with-operating-turret)
- [Bill of Material (PDF)](docs/3D%20Printed%20ESP32%20RC%20Tank%20with%20Adjustable%20Suspension%20and%20Blaster%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/3D%20Printed%20ESP32%20RC%20Tank%20with%20Adjustable%20Suspension%20and%20Blaster%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 142 print files (STEP) this build uses, unchanged from the original and renamed with a subassembly prefix (01 Body ... 09 Remote).
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2023-04-13`): STEP files, the three Arduino sketches and two pin lists in `files/` and the author's step photos in `images/`. Unchanged; same-name files from different steps carry a `(stepNN)` suffix.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: TRDB (Thomas Boehm), 3D Printed DIY Remote Controlled Tank With Operational Gun - https://www.instructables.com/3D-Printed-DIY-Remote-Controlled-Tank-With-Operati/ (Instructable `Instructable, published 2023-04-13`).

Creative Commons Attribution 4.0 International (CC BY 4.0) - see `LICENSE.md`. The original Instructable, its print files, sketches, pin lists and photos were published by TRDB (Thomas Boehm) under CC BY 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author and indicate changes.

Changes in this repository: a new build guide (flashing and bench-testing the three ESP32 boards with the Arduino core version the sketches need, print list by subassembly, cut list for the aluminium bars and lead screws, assembly of each subassembly, wiring tables from the pin lists, actuator and battery voltage calibration, first drive, blaster safety, troubleshooting), a Bill of Material with US-available parts and one row per screw size and bearing type, and the STEP files renamed by subassembly. Print files and sketches unchanged.

# MoodKey-
Moodkey is a small, pocket-sized robotic keychain with a face. A tiny OLED screen shows expressions such as a smile or a dizzy spiral, and the keychain reacts when the child interacts with it. It is a toy, a companion and a learning tool in one: something a child can carry, play with and, because it is open source, open up and understand.
This is a free open source project by me and my team it is designed so that anyone can improve or add to its code and design.
we will be adding the schematic and PCB layout in the future along with the code and pin outs.
Please us this link to go to the main webpage: 
https://aoun-mectro.github.io/MoodKey/

# Moodkey: The Interactive Robot

**Your little interactive buddy.** Moodkey is a pocket-sized robotic keychain with a face. A tiny OLED screen shows expressions (bored, happy, dizzy, angry) and the keychain reacts to how you treat it. It is open source, built on an ESP32, and designed so that anyone can open it up, read the code, and change how it looks and behaves.

> ICT Theme Project 2026 · ICT in Education & IoT · Department of Mechatronics Engineering

---

## Table of contents

1. [Why Moodkey exists](#why-moodkey-exists)
2. [How it behaves](#how-it-behaves)
3. [Roadmap](#roadmap)
4. [Hardware](#hardware)
5. [Wiring and pinout](#wiring-and-pinout)
6. [Getting started](#getting-started)
7. [Tuning the behaviour](#tuning-the-behaviour)
8. [Customise it: add your own face](#customise-it-add-your-own-face)
9. [Using a different ESP32 board](#using-a-different-esp32-board)
10. [How the firmware works](#how-the-firmware-works)
11. [Privacy and safety](#privacy-and-safety)
12. [How Moodkey is different](#how-moodkey-is-different)
13. [Project status](#project-status)
14. [Contributing](#contributing)
15. [License](#license)
16. [Team](#team)

---

## Why Moodkey exists

Children spend a lot of time on phones. We wanted to build something physical and social instead: a small character you carry, show to friends and play with, without a screen full of apps.

Moodkey comes from two things we loved as kids:

- **Pokémon cards.** We were drawn to the characters and their expressions.
- **Toy cars we took apart.** We loved opening them up to see the motors and wires.

Moodkey blends the two: a character with moods, in a gadget you are meant to open up and understand.

It is also a hands-on way for new students to see how **mechanical, electrical and computer science** come together in **mechatronics**: a button and a sensor (electrical), a small enclosure (mechanical), and a state machine with graphics (software), all in one project that fits in a pocket.

We are making it open source so that:

- kids and students can learn by reading, changing and rebuilding it;
- teachers can use it in class without asking permission;
- the community can add faces, features and fixes we would not think of;
- parents can inspect exactly what the device does.

## How it behaves

Stage 1 uses **one button**. The face on the OLED reacts like this:

| What you do | What Moodkey shows | Duration |
| --- | --- | --- |
| Do nothing | **Bored** (half-closed eyes, pupils drifting, flat mouth) | until you touch it |
| Short press | **Happy** (smiling eyes and mouth) | 2.5 s, then back to bored |
| Long press (hold about 0.6 s) | **Dizzy** (spinning spiral eyes, wobbly mouth) | 2.5 s, then back to bored |
| Press it many times in a row (5 presses within 2.5 s) | **Angry** (slanted eyes, frown, small tremble) | 4 s, then back to bored |

If you keep mashing the button while it is angry, it stays angry. The long press reacts while you are still holding the button, so you get feedback right away.

## Roadmap

- [x] **Stage 1: button.** One button controls the faces (this is the current firmware).
- [ ] **Stage 2: motion.** Replace the button with a motion sensor (GY-521, MPU6050) so the keychain reacts to being shaken, tilted, flipped or left alone.
- [ ] **Stage 3: sound.** Add a speaker and a microSD card so Moodkey can play songs you download onto it, with matching faces.
- [ ] **Custom board and enclosure.** Replace the breadboard with a small PCB and a 3D-printed shell, with the battery fully enclosed.
- [ ] **Learning material.** Simple lessons and challenges such as "design your own face" and "make it react to a shake".
- [ ] **Community faces.** A place to share faces, songs and enclosure designs.

Ideas for Stage 2 reactions (planned, not yet implemented): shake = dizzy, tilt = sleepy, upside-down = surprised, left still for a long time = asleep.

## Hardware

### Stage 1 (what you need to build it today)

| Part | Notes |
| --- | --- |
| ESP32 development board | Developed on an **ESP32 DevKit V1 (WROOM)**. See [Using a different ESP32 board](#using-a-different-esp32-board). |
| 0.96" OLED display, 128×64, I2C (SSD1306) | Address `0x3C` (some boards use `0x3D`). |
| 1× tactile push button | Wired between a GPIO pin and GND. |
| Breadboard and jumper wires | For prototyping. |
| USB cable | Power and programming. |

### Later stages (planned)

| Part | Stage | Purpose |
| --- | --- | --- |
| GY-521 module (MPU6050 accelerometer + gyroscope) | 2 | Motion reactions. |
| I2S amplifier (for example MAX98357A), small speaker | 3 | Sound. |
| microSD module | 3 | Stores songs. |
| LiPo cell (about 400 mAh) with a protected charging board (for example TP4056) | Product | Portable power. |
| PCB board and 3D-printed enclosure | Product | Final form factor. |

We chose parts that are cheap and easy to find in Pakistan.

## Wiring and pinout

### Stage 1 (ESP32 DevKit V1)

| Signal | ESP32 pin | Connects to |
| --- | --- | --- |
| I2C SDA | GPIO 21 | OLED SDA |
| I2C SCL | GPIO 22 | OLED SCL |
| 3.3 V | 3V3 | OLED VCC |
| Ground | GND | OLED GND |
| Button | GPIO 4 | one side of the button; the other side goes to GND |

The button uses the ESP32's internal pull-up resistor (`INPUT_PULLUP`), so **no external resistor is needed**. A press reads as `LOW`.

### Planned pins for later stages (proposed, not yet built)

| Signal | ESP32 pin | Stage |
| --- | --- | --- |
| GY-521 SDA / SCL | GPIO 21 / 22 (shares the OLED bus, address `0x68`) | 2 |
| I2S BCLK / LRC / DIN | GPIO 26 / 25 / 27 | 3 |
| microSD SCK / MISO / MOSI / CS | GPIO 18 / 19 / 23 / 5 | 3 |

These pin choices do not conflict with each other. They are proposals, so check them against your own board.

## Getting started

1. **Install the Arduino IDE** and add ESP32 board support.
2. **Install the libraries** from the Library Manager:
   - `Adafruit SSD1306`
   - `Adafruit GFX Library`
3. **Wire** the OLED and the button as shown above.
4. **Open** `keychain_face.ino`.
5. **Select the board:** `DOIT ESP32 DEVKIT V1` (or `ESP32 Dev Module`) and the right port.
6. **Upload.** You should see the bored face. Press the button to try the other faces.

**Troubleshooting**

- *Blank screen:* check SDA and SCL, and try changing `OLED_ADDR` from `0x3C` to `0x3D`. If the display is not found, the sketch stops on purpose (it loops forever in `setup()`).
- *Button does nothing:* make sure it connects GPIO 4 to GND and that you are not using a button pin that has a different meaning on your board.
- *Compile errors about the display:* confirm both Adafruit libraries are installed.

## Tuning the behaviour

All the timing values are constants at the top of the sketch:

| Constant | Default | What it does |
| --- | --- | --- |
| `LONG_PRESS_MS` | 600 | How long you hold before it counts as a long press (dizzy). |
| `REACTION_MS` | 2500 | How long happy and dizzy stay on screen. |
| `ANGRY_MS` | 4000 | How long angry stays on screen. |
| `DEBOUNCE_MS` | 30 | Button debounce time. |
| `ANGRY_PRESSES` | 5 | Number of quick presses that makes it angry. |
| `ANGRY_WINDOW_MS` | 2500 | The time window for those presses. |

Make it easier to anger by lowering `ANGRY_PRESSES`, or give it a longer fuse by raising `ANGRY_WINDOW_MS`.

## Customise it: add your own face

Faces are plain drawing functions, so adding one takes three small edits.

1. **Add the face to the enum:**

   ```cpp
   enum Face { BORED, HAPPY, DIZZY, ANGRY, MYFACE };
   ```

2. **Write a drawing function** using the Adafruit GFX calls (`fillRoundRect`, `fillCircle`, `drawLine` and so on). The screen is 128×64 pixels, and the eyes in the existing faces sit at `EYE_L_X = 36`, `EYE_R_X = 92`, `EYE_Y = 26`:

   ```cpp
   void drawMyFace() {
     display.fillCircle(EYE_L_X, EYE_Y, 10, WHITE);
     display.fillCircle(EYE_R_X, EYE_Y, 10, WHITE);
     display.drawFastHLine(48, 54, 32, WHITE);
   }
   ```

3. **Show it** by adding a case to the `switch` in `loop()` and triggering it with `setFace(MYFACE, REACTION_MS);` from whichever input you like:

   ```cpp
   case MYFACE: drawMyFace(); break;
   ```

Because the faces are separate from the input handling, the same faces will work when Stage 2 replaces the button with motion events.

## Using a different ESP32 board

The sketch is written for the ESP32 DevKit V1, but other ESP32 boards, including small "mini" boards, can work.

- **Change the pin numbers** at the top of the sketch (`SDA_PIN`, `SCL_PIN`, `BTN_PIN`) to pins your board exposes.
- **Check the exact chip** before you buy. Small boards sold as "ESP32 mini" can be a classic ESP32, an ESP32-C3, or even an ESP8266. Moodkey targets the ESP32 family. We do **not** recommend the ESP8266, because it is a poor fit for the planned audio stage.
- Boards with a different chip may have different default I2C pins and may need a different board selection in the Arduino IDE.

## How the firmware works

The sketch is a small state machine:

- **Faces** are `BORED`, `HAPPY`, `DIZZY` and `ANGRY`. `BORED` is the idle state.
- **`setFace(face, duration)`** switches to a face and sets a timer. When the timer runs out, the loop returns to `BORED`.
- **`readButton()`** debounces the button and classifies each press:
  - released before `LONG_PRESS_MS` → `onShortPress()`
  - held for `LONG_PRESS_MS` → `onLongPress()` (fires while still held)
- **`registerPress()`** keeps the times of the last `ANGRY_PRESSES` short presses in a small ring buffer. If they all fall inside `ANGRY_WINDOW_MS`, the next face is `ANGRY`.
- **`loop()`** runs about every 30 ms: read the button, expire the face timer, clear the frame, draw the current face, flush to the display.

Because input and faces are separate, replacing the button with a motion sensor later only changes *where events come from*. The faces stay the same.

## Privacy and safety

- **No camera, no microphone, no accounts, no ads, no data collection.** Moodkey does not use Wi-Fi or Bluetooth.
- **Open code and hardware**, so you can check exactly what it does.
- **Battery safety (for later stages and any built product):** use a protected LiPo cell with a proper charging circuit, keep the battery fully enclosed, avoid small detachable parts, and state a recommended age on the packaging. Treat LiPo cells with care.

## How Moodkey is different

Similar reactive gadgets and digital pets already exist, including products sold in Pakistan. They are closed products: you cannot see their design or code, which parts they use or how they work, and they are made for entertainment.

Moodkey is built for **learning as well as play**:

- the hardware design and code are open;
- you can see and change every part;
- we provide guides so you can design your own faces and looks instead of choosing from a fixed range.

## Project status

| Item | Status |
| --- | --- |
| Stage 1 firmware (one button, four faces) | Written |
| Stage 1 bench test on the real board | In progress |
| Stage 2 (motion) | Planned |
| Stage 3 (sound) | Planned |
| Custom PCB and enclosure | Planned |
| Build guides and lessons | Planned |

## Contributing

Contributions are welcome, especially from students and first-time contributors. Good first ideas:

- new faces (surprised, sleepy, in love, and your own)
- improvements to the bored and angry animations
- Stage 2 motion code for the GY-521
- wiring diagrams, schematics and enclosure designs
- translations and beginner-friendly guides

To contribute: fork the repository, create a branch, make your change, and open a pull request describing what you changed and how you tested it. Please open an issue first for big changes.

## License

# Moodkey: The Interactive Robot

**Your little interactive buddy.** Moodkey is a pocket-sized robotic keychain with a face. A tiny OLED screen shows expressions (bored, happy, dizzy, angry) and the keychain reacts to how you treat it. It is open source, built on an ESP32, and designed so that anyone can open it up, read the code, and change how it looks and behaves.

> ICT Theme Project 2026 · ICT in Education & IoT · Department of Mechatronics Engineering

---

## Table of contents

1. [Why Moodkey exists](#why-moodkey-exists)
2. [How it behaves](#how-it-behaves)
3. [Roadmap](#roadmap)
4. [Hardware](#hardware)
5. [Wiring and pinout](#wiring-and-pinout)
6. [Getting started](#getting-started)
7. [Tuning the behaviour](#tuning-the-behaviour)
8. [Customise it: add your own face](#customise-it-add-your-own-face)
9. [Using a different ESP32 board](#using-a-different-esp32-board)
10. [How the firmware works](#how-the-firmware-works)
11. [Privacy and safety](#privacy-and-safety)
12. [How Moodkey is different](#how-moodkey-is-different)
13. [Project status](#project-status)
14. [Contributing](#contributing)
15. [License](#license)
16. [Team](#team)

---

## Why Moodkey exists

Children spend a lot of time on phones. We wanted to build something physical and social instead: a small character you carry, show to friends and play with, without a screen full of apps.

Moodkey comes from two things we loved as kids:

- **Pokémon cards.** We were drawn to the characters and their expressions.
- **Toy cars we took apart.** We loved opening them up to see the motors and wires.

Moodkey blends the two: a character with moods, in a gadget you are meant to open up and understand.

It is also a hands-on way for new students to see how **mechanical, electrical and computer science** come together in **mechatronics**: a button and a sensor (electrical), a small enclosure (mechanical), and a state machine with graphics (software), all in one project that fits in a pocket.

We are making it open source so that:

- kids and students can learn by reading, changing and rebuilding it;
- teachers can use it in class without asking permission;
- the community can add faces, features and fixes we would not think of;
- parents can inspect exactly what the device does.

## How it behaves

Stage 1 uses **one button**. The face on the OLED reacts like this:

| What you do | What Moodkey shows | Duration |
| --- | --- | --- |
| Do nothing | **Bored** (half-closed eyes, pupils drifting, flat mouth) | until you touch it |
| Short press | **Happy** (smiling eyes and mouth) | 2.5 s, then back to bored |
| Long press (hold about 0.6 s) | **Dizzy** (spinning spiral eyes, wobbly mouth) | 2.5 s, then back to bored |
| Press it many times in a row (5 presses within 2.5 s) | **Angry** (slanted eyes, frown, small tremble) | 4 s, then back to bored |

If you keep mashing the button while it is angry, it stays angry. The long press reacts while you are still holding the button, so you get feedback right away.

## Roadmap

- [x] **Stage 1: button.** One button controls the faces (this is the current firmware).
- [ ] **Stage 2: motion.** Replace the button with a motion sensor (GY-521, MPU6050) so the keychain reacts to being shaken, tilted, flipped or left alone.
- [ ] **Stage 3: sound.** Add a speaker and a microSD card so Moodkey can play songs you download onto it, with matching faces.
- [ ] **Custom board and enclosure.** Replace the breadboard with a small PCB and a 3D-printed shell, with the battery fully enclosed.
- [ ] **Learning material.** Simple lessons and challenges such as "design your own face" and "make it react to a shake".
- [ ] **Community faces.** A place to share faces, songs and enclosure designs.

Ideas for Stage 2 reactions (planned, not yet implemented): shake = dizzy, tilt = sleepy, upside-down = surprised, left still for a long time = asleep.

## Hardware

### Stage 1 (what you need to build it today)

| Part | Notes |
| --- | --- |
| ESP32 development board | Developed on an **ESP32 DevKit V1 (WROOM)**. See [Using a different ESP32 board](#using-a-different-esp32-board). |
| 0.96" OLED display, 128×64, I2C (SSD1306) | Address `0x3C` (some boards use `0x3D`). |
| 1× tactile push button | Wired between a GPIO pin and GND. |
| Breadboard and jumper wires | For prototyping. |
| USB cable | Power and programming. |

### Later stages (planned)

| Part | Stage | Purpose |
| --- | --- | --- |
| GY-521 module (MPU6050 accelerometer + gyroscope) | 2 | Motion reactions. |
| I2S amplifier (for example MAX98357A), small speaker | 3 | Sound. |
| microSD module | 3 | Stores songs. |
| LiPo cell (about 400 mAh) with a protected charging board (for example TP4056) | Product | Portable power. |
| PCB board and 3D-printed enclosure | Product | Final form factor. |

We chose parts that are cheap and easy to find in Pakistan.

## Wiring and pinout

### Stage 1 (ESP32 DevKit V1)

| Signal | ESP32 pin | Connects to |
| --- | --- | --- |
| I2C SDA | GPIO 21 | OLED SDA |
| I2C SCL | GPIO 22 | OLED SCL |
| 3.3 V | 3V3 | OLED VCC |
| Ground | GND | OLED GND |
| Button | GPIO 4 | one side of the button; the other side goes to GND |

The button uses the ESP32's internal pull-up resistor (`INPUT_PULLUP`), so **no external resistor is needed**. A press reads as `LOW`.

### Planned pins for later stages (proposed, not yet built)

| Signal | ESP32 pin | Stage |
| --- | --- | --- |
| GY-521 SDA / SCL | GPIO 21 / 22 (shares the OLED bus, address `0x68`) | 2 |
| I2S BCLK / LRC / DIN | GPIO 26 / 25 / 27 | 3 |
| microSD SCK / MISO / MOSI / CS | GPIO 18 / 19 / 23 / 5 | 3 |

These pin choices do not conflict with each other. They are proposals, so check them against your own board.

## Getting started

1. **Install the Arduino IDE** and add ESP32 board support.
2. **Install the libraries** from the Library Manager:
   - `Adafruit SSD1306`
   - `Adafruit GFX Library`
3. **Wire** the OLED and the button as shown above.
4. **Open** `keychain_face.ino`.
5. **Select the board:** `DOIT ESP32 DEVKIT V1` (or `ESP32 Dev Module`) and the right port.
6. **Upload.** You should see the bored face. Press the button to try the other faces.

**Troubleshooting**

- *Blank screen:* check SDA and SCL, and try changing `OLED_ADDR` from `0x3C` to `0x3D`. If the display is not found, the sketch stops on purpose (it loops forever in `setup()`).
- *Button does nothing:* make sure it connects GPIO 4 to GND and that you are not using a button pin that has a different meaning on your board.
- *Compile errors about the display:* confirm both Adafruit libraries are installed.

## Tuning the behaviour

All the timing values are constants at the top of the sketch:

| Constant | Default | What it does |
| --- | --- | --- |
| `LONG_PRESS_MS` | 600 | How long you hold before it counts as a long press (dizzy). |
| `REACTION_MS` | 2500 | How long happy and dizzy stay on screen. |
| `ANGRY_MS` | 4000 | How long angry stays on screen. |
| `DEBOUNCE_MS` | 30 | Button debounce time. |
| `ANGRY_PRESSES` | 5 | Number of quick presses that makes it angry. |
| `ANGRY_WINDOW_MS` | 2500 | The time window for those presses. |

Make it easier to anger by lowering `ANGRY_PRESSES`, or give it a longer fuse by raising `ANGRY_WINDOW_MS`.

## Customise it: add your own face

Faces are plain drawing functions, so adding one takes three small edits.

1. **Add the face to the enum:**

   ```cpp
   enum Face { BORED, HAPPY, DIZZY, ANGRY, MYFACE };
   ```

2. **Write a drawing function** using the Adafruit GFX calls (`fillRoundRect`, `fillCircle`, `drawLine` and so on). The screen is 128×64 pixels, and the eyes in the existing faces sit at `EYE_L_X = 36`, `EYE_R_X = 92`, `EYE_Y = 26`:

   ```cpp
   void drawMyFace() {
     display.fillCircle(EYE_L_X, EYE_Y, 10, WHITE);
     display.fillCircle(EYE_R_X, EYE_Y, 10, WHITE);
     display.drawFastHLine(48, 54, 32, WHITE);
   }
   ```

3. **Show it** by adding a case to the `switch` in `loop()` and triggering it with `setFace(MYFACE, REACTION_MS);` from whichever input you like:

   ```cpp
   case MYFACE: drawMyFace(); break;
   ```

Because the faces are separate from the input handling, the same faces will work when Stage 2 replaces the button with motion events.

## Using a different ESP32 board

The sketch is written for the ESP32 DevKit V1, but other ESP32 boards, including small "mini" boards, can work.

- **Change the pin numbers** at the top of the sketch (`SDA_PIN`, `SCL_PIN`, `BTN_PIN`) to pins your board exposes.
- **Check the exact chip** before you buy. Small boards sold as "ESP32 mini" can be a classic ESP32, an ESP32-C3, or even an ESP8266. Moodkey targets the ESP32 family. We do **not** recommend the ESP8266, because it is a poor fit for the planned audio stage.
- Boards with a different chip may have different default I2C pins and may need a different board selection in the Arduino IDE.

## How the firmware works

The sketch is a small state machine:

- **Faces** are `BORED`, `HAPPY`, `DIZZY` and `ANGRY`. `BORED` is the idle state.
- **`setFace(face, duration)`** switches to a face and sets a timer. When the timer runs out, the loop returns to `BORED`.
- **`readButton()`** debounces the button and classifies each press:
  - released before `LONG_PRESS_MS` → `onShortPress()`
  - held for `LONG_PRESS_MS` → `onLongPress()` (fires while still held)
- **`registerPress()`** keeps the times of the last `ANGRY_PRESSES` short presses in a small ring buffer. If they all fall inside `ANGRY_WINDOW_MS`, the next face is `ANGRY`.
- **`loop()`** runs about every 30 ms: read the button, expire the face timer, clear the frame, draw the current face, flush to the display.

Because input and faces are separate, replacing the button with a motion sensor later only changes *where events come from*. The faces stay the same.

## Privacy and safety

- **No camera, no microphone, no accounts, no ads, no data collection.** Moodkey does not use Wi-Fi or Bluetooth.
- **Open code and hardware**, so you can check exactly what it does.
- **Battery safety (for later stages and any built product):** use a protected LiPo cell with a proper charging circuit, keep the battery fully enclosed, avoid small detachable parts, and state a recommended age on the packaging. Treat LiPo cells with care.

## How Moodkey is different

Similar reactive gadgets and digital pets already exist, including products sold in Pakistan. They are closed products: you cannot see their design or code, which parts they use or how they work, and they are made for entertainment.

Moodkey is built for **learning as well as play**:

- the hardware design and code are open;
- you can see and change every part;
- we provide guides so you can design your own faces and looks instead of choosing from a fixed range.

## Project status

| Item | Status |
| --- | --- |
| Stage 1 firmware (one button, four faces) | Written |
| Stage 1 bench test on the real board | In progress |
| Stage 2 (motion) | Planned |
| Stage 3 (sound) | Planned |
| Custom PCB and enclosure | Planned |
| Build guides and lessons | Planned |

## Contributing

Contributions are welcome, especially from students and first-time contributors. Good first ideas:

- new faces (surprised, sleepy, in love, and your own)
- improvements to the bored and angry animations
- Stage 2 motion code for the GY-521
- wiring diagrams, schematics and enclosure designs
- translations and beginner-friendly guides

To contribute: fork the repository, create a branch, make your change, and open a pull request describing what you changed and how you tested it. Please open an issue first for big changes.

## License

Copyright (C) <2026> <Aoun.M>

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program; if not, see <https://gnu.org>.


## Team

- Aoun Muhammad (group leader)
- Muhammad Faizan Abbas
- Zirwa Khalid

Department of Mechatronics Engineering · ICT Theme Project 2026 · ICT in Education & IoT

## Acknowledgements

Built with the Adafruit SSD1306 and Adafruit GFX libraries and the ESP32 Arduino core.

## Team

- Aoun Muhammad (group leader)
- Muhammad Faizan Abbas
- Zirwa Khalid

Department of Mechatronics Engineering · ICT Theme Project 2026 · ICT in Education & IoT

## Acknowledgements

Built with the Adafruit SSD1306 and Adafruit GFX libraries and the ESP32 Arduino core.

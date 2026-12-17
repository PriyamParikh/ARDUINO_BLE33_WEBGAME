# ARDUINO_BLE33_WEBGAME

A handheld Arduino controller turns three movements into a self-paced exercise game. Pitch moves the character left. Roll moves it right. Yaw lets the player interact with a nearby object.

The project explores upper-limb exercise for people with Parkinson’s disease. Players can train the controller with either hand. Five activities increase the movement targets without imposing deadlines or deducting points.

[Quick start](#quick-start-on-windows) · [Try the dataset](#try-the-dataset-without-hardware) · [Connect the controller](#connect-the-controller) · [Game levels](#game-levels) · [Results](#dataset-and-results)

| Handheld controller | Inside the enclosure |
| :---: | :---: |
| <img src="docs/controller.jpg" width="265" alt="Round 3D-printed enclosure with a central grip, switch and charging cable"> | <img src="docs/interior.jpg" width="265" alt="Open enclosure showing the Arduino board, battery and wiring"> |

## Quick start on Windows

1. Download the repository ZIP and extract it before opening the application.
2. For all five levels, apply the [optional target-reset fix](#optional-target-reset-fix) first.
3. Open [app](app/) and double-click `START_TRAINER.bat`.
4. Keep the PowerShell window open throughout the session.
5. Open [http://localhost:8000/](http://localhost:8000/) in Chrome or Edge.

The launcher uses Windows PowerShell. Training and prediction run locally in the browser. No Python installation, cloud account or second Arduino is required.

### Try the dataset without hardware

1. Select **Load Project** and open [example.motionweb.json](data/example.motionweb.json).
2. Open **Collect + Train**. Check for 20 windows each under A, B and C.
3. Clear the unused fourth label if it appears. Select **Update labels**.
4. Select **Random Forest**, **KNN** or **Linear SVM (Web)**.
5. Click **Train model**. Review the accuracy and confusion matrix.
6. Open **Realtime Testing + Game**. Wait for the game to connect.
7. Try **Test C** near the centre plant. Then try **Test A** and **Test B**.

The example contains the [60 original feature rows](data/motion_dataset.csv) in project format. It contains no trained model, raw recordings or personal calibration. Live motion recognition requires the controller.

## Connect the controller

Use an Arduino Nano 33 BLE Sense Rev2 and a USB data cable. You also need a Bluetooth-enabled computer and the Arduino IDE.

1. Install **ArduinoBLE** and **Arduino_BMI270_BMM150** using the IDE’s Library Manager.
2. Open the [transmitter sketch](firmware/NanoMotion_WebBluetooth_TX_v10_50Hz_FINAL/NanoMotion_WebBluetooth_TX_v10_50Hz_FINAL.ino).
3. Select the Nano 33 BLE Sense Rev2 and its USB port.
4. Upload the sketch. Keep the board powered during use.
5. Start the [local trainer](#quick-start-on-windows). Click **Connect NanoMotionBLE**.
6. Select **NanoMotionBLE** in the Bluetooth dialogue.
7. Check that the live plots update at approximately 50 Hz.

USB is used for programming. Web Bluetooth carries the motion readings during play.

### Calibrate and train your own movements

1. Start a fresh session to keep your recordings separate from the example.
2. Open **Live Plot + Calibration**. Rest the controller on a stable surface.
3. Select **Calibrate offset/noise** and keep the controller still for 300 readings.
4. At 50 Hz, this takes approximately six seconds. Click **Apply calibration**.
5. Under **Collect + Train**, enter `A`, `B` and `C` in order. Clear Motion 4 and select **Update labels**.
6. Choose a label under **Selected motion**. Click **Collect selected**. Follow the preparation and recording prompts.
7. Record 20 windows per motion, using 60 readings per window.
8. Select an algorithm and click **Train model**. Use **Save Project** before closing.

| Label | Trained movement | Game key | Action |
| :---: | --- | :---: | --- |
| A | Pitch | `a` | Move left |
| B | Roll | `b` | Move right |
| C | Yaw | `c` | Interact with a nearby target |

These labels describe the movements used during training. The classifier recognises sensor patterns without calculating joint angles.

### Play and save

Open **Realtime Testing + Game**. Select **Load Built-in Elderly Game** if the game is missing. Enable game control and select **Hold**. Start with 40% minimum confidence and two consecutive matching predictions. Select **Start realtime testing**.

Move towards a target before performing C. Release C before repeating the action. Use **Release All** to clear a held command.

- **Save Project** saves the dataset, settings, calibration and any trained model.
- **Load Project** accepts project JSON files. It cannot import a CSV directly.
- **Export Dataset CSV** saves labelled features for analysis. It does not export a gameplay log.

To finish, stop testing, disconnect the controller and close the trainer tab. Run `app/STOP_SERVER.bat` or close the server window.

## Game levels

Each level tracks movement in both directions and successful actions separately. The times below are cumulative movement targets. Players can pause without losing points.

| Level | Setting | Left | Right | Action near a target |
| :---: | --- | ---: | ---: | --- |
| 1 | Tulsi Garden | 3 s | 3 s | Water plants twice |
| 2 | Diya Courtyard | 5 s | 5 s | Light three lamps |
| 3 | Rangoli Path | 7 s | 7 s | Add colour four times |
| 4 | Lotus Pond | 9 s | 9 s | Place five lotuses |
| 5 | Peacock Garden | 12 s | 12 s | Greet peacocks six times |

Completing level five starts another cycle in Tulsi Garden. Version 16 does not automatically generate a session log.

### Optional target-reset fix

The original [v16 application](app/) has three target positions per level. A fourth interaction can trigger a JavaScript error when targets reset. This affects levels three to five.

To use the fix, close the server and duplicate the entire `app` folder. Copy the [corrected HTML file](optional-fix/Wireless_Motion_Trainer_STANDALONE_v16_GAME_SCOPE_FIXED.html) into the duplicate, replacing its matching file. Run `START_TRAINER.bat` inside that copy. The supplied firmware and original application remain unchanged.

The correction allows the game to select another target after resetting. A JavaScript test checked the action counts and return to level one. Physical controller testing remains necessary.

## Dataset and results

The [dataset](data/motion_dataset.csv) contains 60 labelled windows, with 20 per movement. Each row contains one label and 52 numerical features.

- Six channels record acceleration and angular velocity along three axes.
- Each channel contributes eight statistics. These include mean, standard deviation, minimum, maximum, median and range. Root mean square and mean square complete the eight.
- Mean and standard deviation of both vector magnitudes add four features.

The trainer reserves five windows per class for testing. This leaves 45 training windows and 15 test windows. In a JavaScript check, each browser model classified all 15 correctly.

The [archived plots](results/) cover a separate five-model comparison. They include confusion matrices, ROC curves, precision–recall curves and feature explanations. The browser offers three training options. The archived plots alone cannot reproduce the original analysis.

[View the five-model comparison](results/comparison.png) · [View permutation importance](results/permutation_importance.png)

The dataset lacks participant and session identifiers. These results cannot establish performance for unseen users or clinical benefit. This prototype supports research into exercise games and voluntary movement recognition.

## Technical reference

| Parameter | Value |
| --- | --- |
| Trainer and firmware | Web trainer v16 and transmitter v10 |
| Inertial sensor | BMI270 accelerometer and gyroscope |
| BLE device name | `NanoMotionBLE` |
| Notification target | 20 ms between packets, approximately 50 Hz |
| Packet format | 14 bytes, little-endian |
| Bytes 0–5 | Three signed 16-bit accelerations, divided by 4096 for g |
| Bytes 6–11 | Three signed 16-bit angular velocities, divided by 16 for °/s |
| Bytes 12–13 | Unsigned 16-bit packet sequence number |
| Default smoothing | Exponential filter with α = 0.25 |
| Prediction window | 60 samples, nominally 1.2 s at 50 Hz |
| Minimum prediction interval | 200 ms |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The trainer page does not open | Keep PowerShell open and check that port 8000 is free. |
| Bluetooth is unavailable | Open the localhost address in Chrome or Edge. Check Bluetooth permissions. |
| The board is missing | Check power, firmware and any existing Bluetooth connection. |
| The model predicts correctly but nothing moves | Check the key mapping and game control setting. Watch the Sent and ACK counters. |
| A nearby action fails | Move closer to an unused target. Release and repeat C after 650 ms. |
| Progress stops after three actions | Apply the [target-reset fix](#optional-target-reset-fix). |

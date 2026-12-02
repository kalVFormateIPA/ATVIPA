# ATVIPA

Legacy iOS games on Apple TV 3 with DS4, MFi and touch bindings.

## Requirements

Jailbroken **AppleTV3,2 / A1469**, **iOS 8.4.4 / 12H1006**, root SSH, `ldid` and a writable system partition. Your computer needs **Python 3.10+ with Tkinter** and must be on the same network as the Apple TV.

## Installation

1. Download `ATVIPA.zip` from **Releases** and extract it.
2. **macOS:** open `atvipa-gui.command`. **Windows:** run `setup-windows.bat`, then `atvipa-gui.bat`.
3. Enter the Apple TV IP and SSH password, select an IPA and click **Install IPA**.
4. Open **ATVIPA** on your TV, select a game and choose a resolution.

Missing ATVIPA is installed automatically. Use compatible, unencrypted ARMv7 IPAs for iOS 8.4.4 or earlier. Allow space for both the archive and extracted game.

## DualShock 4

**ATVIPA → Bluetooth → Find new DualShock 4** → hold **PS + SHARE** → select **Wireless Controller**.

To reconnect, press **PS** and choose **Connect DualShock 4**. If needed, use **PS + SHARE** and **Restart connection**.

For games with native controller support, enable **Controls → DS4 as MFi gamepad** and restart the game. Otherwise, use the binding editor below.

## Binding editor

Launch a game with **MFi disabled**. Use the cursor to position bindings over the game's touch controls.

On the **Apple TV remote**: **PLAY** opens the editor and cycles modes, **SELECT** sets a point, **MENU** saves and closes. Hold **SELECT** near a binding to delete it.

| Mode | Setup |
| --- | --- |
| **TAP** | Select a screen button, then press the DS4 button you want to use. |
| **SWIPE** | Select the start and end, then assign a DS4 control. Holding it keeps the finger at the endpoint. |
| **DOUBLE TAP** | Select a point, then assign a DS4 button for two quick taps. |
| **CAMERA** | Select an empty aiming area. The right stick performs continuous swipes. Adjust camera sensitivity in Controls. |
| **JOYSTICK** | Select the on-screen joystick center, then its outer edge to set the radius. The left stick moves the virtual finger in all directions. |
| **CAM JOYSTICK** | Set center and radius the same way for a camera controlled by the right stick. |

To resize a joystick, select its center and edge again. CAMERA and CAM JOYSTICK replace each other. Other buttons can be held together with either stick. Bindings are saved per game.

**Example:** bind TAP to the fire button and R2; place JOYSTICK over the movement pad; use CAMERA for swipe aiming or CAM JOYSTICK for a separate camera pad.

## Tested games

AppleTV3,2, iOS 8.4.4 and DS4. These exact builds were tested, not full playthroughs.

| Game | Version |
| --- | --- |
| Modern Combat 2: Black Pegasus | 1.2.6 |
| Modern Combat: Sandstorm | 1.4.6 |
| Spider-Man: Total Mayhem | 1.0.1 |
| BackStab | 1.0.0 |
| Shadow Guardian HD | 1.0.1 |
| Shadow Fight 2 | 1.0.0 |
| Vector | 1.0.3 |
| Angry Birds Go! | 1.8.4 HS |
| Minecraft PE | 0.14.2 |
| Asphalt 8: Airborne | 1.1.0 |
| Hill Climb Racing | 1.16.0 |
| Five Nights at Freddy's 4 | 1.2 |
| Bear Haven | 1.07 |
| CSR Classics | 1.1.2 |
| Gangstar Vegas | 1.2.3 / 1.4.1 |
| Gangstar Rio: City of Saints | 1.4.11 |
| Six-Guns | 2.1.0 |
| The Dark Knight Rises | 1.0.2 |
| Trials Frontier | 1.1.0 |
| Swamp Attack | 3.0.1 HS |
| Everlasting Summer | 1.4.1 |
| Subway Surfers | 1.0.1 |
| Ski Safari | 1.0 |
| DEAD TRIGGER | 1.0 |

## Notes

Experimental; clean-device installation has automated tests only. No game IPAs included. BTstack is for personal, non-commercial use. Do not reboot a tethered-jailbroken device without its boot tool.

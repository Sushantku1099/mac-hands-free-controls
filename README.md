<h1 align="center">
  <img src="docs/showcase/cover.png" alt="Hands-free Mac controls, a macOS accessibility guide" width="100%">
</h1>

<p align="center">
  <strong>Point with your head, smile to click, scroll with Dwell, and switch desktops.</strong>
</p>

<p align="center">
  <a href="#quick-start"><img alt="macOS accessibility" src="https://img.shields.io/badge/macOS-Accessibility-29665C?style=flat-square"></a>
  <a href="#quick-start"><img alt="Built-in controls" src="https://img.shields.io/badge/Setup-Built--in%20controls-24578A?style=flat-square"></a>
  <a href="#verification"><img alt="Tested on macOS 27.2.1" src="https://img.shields.io/badge/Tested-macOS%2027.2.1-4B5563?style=flat-square"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#aircursor-preview">AirCursor preview</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#verification">Verification</a>
</p>

Use your Mac's camera for head movement and facial clicks while your Bluetooth earbuds play audio. The built-in workflow starts in System Settings and requires no download. Tested on a MacBook Air with boAt Airdopes 141 Elite ANC.

| Point | Click | Scroll | Switch desktops |
| :--- | :--- | :--- | :--- |
| Move your head with Head Pointer | Smile to left-click | Hold the pointer over a Dwell arrow | Open Mission Control with a Hot Corner |

## Quick start

You’ll need a Mac with a built-in or connected camera. Bluetooth earbuds are optional.

### 1. Connect your earbuds for audio

1. Pair the earbuds in **System Settings → Bluetooth**.
2. Select them under **System Settings → Sound → Output**. Use **Play sound** in Sound settings to check that you can hear the test tone.

### 2. Move the pointer and smile to click

1. Open **System Settings → Accessibility → Pointer Control** and turn on **Head Pointer**. Move your head to test the pointer. The info button lets you choose a camera or adjust the speed.
2. Click the info button next to **Alternate Pointer Actions**. Choose **Add (+) → Facial expression → Next**.
3. Assign **Smile** to **Left Click**. Select **Done**, then **OK**, and turn on **Alternate Pointer Actions**. Enable **Show actions visually** in its options if you want feedback when macOS recognizes the expression.
4. Point at **Play sound** and smile showing your teeth. The button should play a sound through the selected output.

[Apple’s Head Pointer guide](https://support.apple.com/en-ca/guide/mac-help/mchlb2d4782b/mac) · [Pointer Control options](https://support.apple.com/en-ie/guide/mac-help/unac899/27/mac/27)

### 3. Scroll with Dwell

1. Go to **System Settings → Accessibility → Keyboard** and turn on **Accessibility Keyboard**. Open its info button and enable **Show dwell actions in menu bar**.
2. Click **–** on the floating keyboard to minimize it. This keeps Dwell available. The **×** button turns the Accessibility Keyboard off.
3. Choose **Dwell → Scroll Menu** from the menu bar. Hold the pointer over the content of a long page until the scroll arrows appear. Move to **↓** or **↑** and hold again.
4. Choose **Pause Dwell** when you’re done. The same menu offers **Right Click**, **Double-Click**, and **Drag and Drop**. To drag, dwell on the item to pick it up, then dwell over the destination to drop it.

[Apple’s Dwell controls and menu screenshot](https://support.apple.com/en-my/guide/mac-help/mchl437b47b0/27/mac/27)

### 4. Switch desktops hands-free

1. Open **System Settings → Desktop & Dock → Hot Corners**. Assign **Mission Control** to an unused corner, such as **top-left**, without a modifier key. Select **Done**.
2. If the same corner opens the keyboard, open **Accessibility → Keyboard → Accessibility Keyboard info → Dwell Corners** and set that corner to **–**.
3. Move the pointer into the corner with your head. In Mission Control, move along the top edge and smile to click **Desktop 2**. Repeat and choose **Desktop 1** to go back. Use **+** in the Spaces bar if you need a second desktop.

[Apple’s Hot Corners guide](https://support.apple.com/en-lb/guide/mac-help/mchlp3000/mac) · [Apple’s Spaces guide](https://support.apple.com/guide/mac-help/work-in-multiple-spaces-mh14112/mac)

## AirCursor preview

[![AirCursor’s official guided-tour screenshot with a Click me button, a live tracking indicator, and hover, nod, and stem-press options](docs/showcase/aircursor-guided-tour.png)](docs/showcase/aircursor-guided-tour.png)

*This is the optional AirCursor tour for supported motion-tracking headphones.* [Upstream screenshot](https://github.com/m-afham/AirCursor/blob/b1ac85182a27b1d766ac487df22a6a908a4188f7/docs/screenshots/tryit.png) · [Image license](docs/showcase/aircursor-screenshot-license.txt)

<details>
<summary>Install AirCursor for supported headphones</summary>

AirCursor requires macOS 15 or later and lists AirPods Pro, AirPods Max, AirPods (3rd generation or later), and Beats Fit Pro.

1. Download the official release ZIP, unzip it, and move **AirCursor.app** to **Applications**.
2. Open AirCursor and follow its guided tour. Review the access requests for Accessibility, Motion, and Bluetooth.
3. Put on the headphones and select them under **Control Center → Sound**. Test by moving your head and holding the pointer over the tour’s button.

[Official AirCursor releases](https://github.com/m-afham/AirCursor/releases/latest) · [AirCursor requirements](https://github.com/m-afham/AirCursor#requirements)

</details>

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| Dwell countdown keeps restarting | Set **Default dwell time** to **2 seconds** and **Dwell movement tolerance** to **35 pixels**. These values worked on the test Mac. |
| Countdown runs but no arrows appear | Test over the body of a long webpage or document with room to scroll in that direction. |
| Dwell icon is missing | Confirm **Show dwell actions in menu bar** is on. If you see **«** in the macOS 27 menu bar, open it to see the hidden icons. |
| AirCursor keeps waiting for motion | Check the model against AirCursor’s requirements and confirm it is selected for sound. With audio-only earbuds, use the camera-based quick start. |

[Apple’s Dwell settings](https://support.apple.com/en-ie/guide/mac-help/mchlae61a6de/27/mac/27) · [AirCursor troubleshooting](https://github.com/m-afham/AirCursor#troubleshooting)

## Verification

On a MacBook Air running macOS 27.2.1, the built-in setup was manually confirmed for pointer movement, Smile-to-click, boAt Airdopes 141 Elite ANC audio, Dwell scrolling, and switching from Desktop 1 to Desktop 2. AirCursor 1.0.7 opened successfully, and those earbuds supplied audio while the Mac camera handled pointing.

<details>
<summary>Return to standard controls</summary>

Choose **Pause Dwell** and turn off **Head Pointer** and **Alternate Pointer Actions** in **Pointer Control**. Restore your previous Hot Corner assignment. Turn off **Accessibility Keyboard** when you no longer need Dwell.

</details>

[Related upstream contribution in AirCursor PR #10](https://github.com/m-afham/AirCursor/pull/10)

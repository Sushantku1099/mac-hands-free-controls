# Hands-free Mac controls

Set up hands-free pointing, clicking, scrolling, and desktop switching on a Mac. You can keep your Bluetooth earbuds as the audio output throughout the camera-based setup.

## Choose your setup

| What you have | What to use |
| --- | --- |
| AirPods Pro, AirPods Max, AirPods (3rd generation or later), or Beats Fit Pro | AirCursor on macOS 15 or later for headphone motion tracking. |
| Bluetooth headphones without AirCursor-compatible motion data, such as boAt Airdopes 141 Elite ANC | The Mac's camera for Head Pointer and facial clicks. Use Dwell for scrolling and a Mission Control Hot Corner for desktop switching. |

[AirCursor requirements](https://github.com/m-afham/AirCursor#requirements) · [boAt specifications](https://support.boat-lifestyle.com/articles/airdopes-true-wireless/141-elite-anc/68cba90ca7a05751a1ace6e5)

## 1. Install AirCursor for supported headphones

1. Download `AirCursor.zip` from the [official AirCursor release](https://github.com/m-afham/AirCursor/releases/latest). Unzip it and move **AirCursor.app** to **Applications**.
2. Open AirCursor and follow its guided tour. Grant AirCursor access when the tour asks. Accessibility lets it send pointer actions, Motion lets it read headphone movement, and Bluetooth lets it find and connect headphones.
3. Put on the supported headphones, then select them under **Control Center → Sound** so the Mac is their audio source.
4. On the tour's test screen, move the pointer with your head and rest over the test button to click. If the app keeps waiting for motion, check **AirCursor Settings → Shortcuts & General → Diagnostics** and confirm the audio output first.

With headphones that only provide Bluetooth audio, continue with the camera-based setup below. It uses macOS accessibility features.

[AirCursor installation and troubleshooting](https://github.com/m-afham/AirCursor#install)

## 2. Set up camera pointing and Smile-to-click

1. Pair your earbuds in **System Settings → Bluetooth**. Under **System Settings → Sound → Output**, select the earbuds. You can use **Play sound** in the Sound settings to check the audio route.
2. Open **System Settings → Accessibility → Pointer Control** and turn on **Head Pointer**. Move your head and confirm the pointer follows. Open the info button next to **Head Pointer** to choose a camera or adjust pointer speed if needed.
3. Open the info button next to **Alternate Pointer Actions**. Select **Add (+) → Facial expression → Next**. Select **Smile** and **Left Click**, then select **Done**.
4. Turn on **Show actions visually** in the action settings if you want an on-screen confirmation when a gesture is recognized. Select **OK**, then turn on **Alternate Pointer Actions**.
5. Point at a safe button, such as **Play sound**, and smile showing your teeth. The click should activate the button while the earbuds handle the sound.

[Apple’s Head Pointer guide](https://support.apple.com/en-ca/guide/mac-help/mchlb2d4782b/mac) · [Apple’s Pointer Control options](https://support.apple.com/en-ie/guide/mac-help/unac899/27/mac/27)

## 3. Scroll with Dwell and minimize the keyboard panel

1. Open **System Settings → Accessibility → Keyboard** and turn on **Accessibility Keyboard**. Open its info button and enable **Show dwell actions in menu bar**.
2. Under **Dwell**, set **Default dwell time** to **2 seconds** and **Dwell movement tolerance** to **35 pixels** as a starting point if small head movements keep restarting the countdown. Keep the default action set to **Pause Dwell** for on-demand use. Select **Done**.
3. Click **–** at the top-left of the floating keyboard to collapse it to the small **Keyboard** tile. Leave the tile collapsed while using Dwell. The **×** button turns the Accessibility Keyboard off.
4. Open the **Dwell** status menu in the Mac menu bar and choose **Scroll Menu**. The Dwell icon changes with the selected action. On macOS 27, if the menu bar shows a **«** overflow button, expand it to see hidden status icons.
5. On a long webpage or document, point inside the content and hold still until scroll arrows appear at the edges. Move the pointer onto **↓** or **↑** and hold it there to scroll. The arrows appear for directions the content can move. Select **Pause Dwell** from the status menu when finished.

The same status menu offers **Right Click**, **Double-Click**, and **Drag and Drop**. For a drag, hold over the item to pick it up, then hold over the destination to drop it.

[Apple’s Dwell guide](https://support.apple.com/en-gb/guide/mac-help/mchl437b47b0/27/mac/27) · [Apple’s timing and movement settings](https://support.apple.com/en-ie/guide/mac-help/mchlae61a6de/27/mac/27)

## 4. Switch desktops hands-free

1. Open **System Settings → Desktop & Dock → Hot Corners**. Choose an unused corner, such as **top-left**, assign **Mission Control**, and select **Done**. Leave the corner without a modifier key so you can trigger it with the pointer alone.
2. If the same corner is assigned to **Hide / Show Home Panel** in **Accessibility → Keyboard → Accessibility Keyboard info → Dwell Corners**, set that one Dwell corner to **–** so it will not reopen the keyboard. You can use the other Dwell corners for their existing actions.
3. Move the pointer with your head into the chosen Hot Corner. In Mission Control, move the pointer along the top edge to reveal the Spaces thumbnails, then smile to click **Desktop 2**. To go back, repeat and choose **Desktop 1**.
4. If you have only one desktop, select **+** in the Mission Control Spaces bar to add another, then select its thumbnail.

[Apple’s Hot Corners guide](https://support.apple.com/en-euro/guide/mac-help/mchlp3000/27/mac/27) · [Apple’s Spaces guide](https://support.apple.com/guide/mac-help/work-in-multiple-spaces-mh14112/27/mac/27)

## Verification

On a MacBook Air running macOS 27.2.1, the official AirCursor 1.0.7 release installed and opened. AirCursor received no usable head-motion data from the boAt Airdopes 141 Elite ANC. With those earbuds selected for audio, the camera-based setup was manually verified for head-controlled pointer movement, Smile-to-click, audio through the earbuds, Dwell scrolling, and switching from Desktop 1 to Desktop 2 without the trackpad.

To return to standard controls, select **Pause Dwell**, turn off **Head Pointer** and **Alternate Pointer Actions** in Pointer Control, and restore your previous Hot Corner setting. Turn off **Accessibility Keyboard** if you no longer need Dwell.

The upstream troubleshooting guide is proposed in [AirCursor pull request #10](https://github.com/m-afham/AirCursor/pull/10).

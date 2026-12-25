<div align="center">

<img src="docs/banner.png" alt="IoT NEXT: say what it should do, watch it work on a 3D board, then send it to a real one" width="100%">

<br><br>

<h1>IoT NEXT</h1>

<b>Build electronics from one sentence, even if you have never touched a board.</b><br>
It picks the parts, draws the wires, writes the program and runs it on a 3D board. No internet needed.

<br>

<img alt="Version 0.1.0" src="https://img.shields.io/badge/Version-0.1.0-00A85A?style=for-the-badge">
<img alt="Works offline" src="https://img.shields.io/badge/Works-offline-0B3B27?style=for-the-badge">
<img alt="No account" src="https://img.shields.io/badge/Account-not%20needed-D21F2F?style=for-the-badge">
<img alt="Price: free" src="https://img.shields.io/badge/Price-free-F5B81C?style=for-the-badge">

<br>

<a href="https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-windows-setup.exe"><img alt="Download for Windows" height="42" src="https://img.shields.io/badge/Download-Windows%20(setup%2C%20128%20MB)-0078D4?style=for-the-badge"></a>
<a href="https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-linux-x86_64.AppImage"><img alt="Download for Linux" height="42" src="https://img.shields.io/badge/Download-Linux%20(AppImage%2C%20134%20MB)-0B3B27?style=for-the-badge"></a>
<a href="https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-android.apk"><img alt="Download for Android" height="42" src="https://img.shields.io/badge/Download-Android%20(APK%2C%2011%20MB)-3DDC84?style=for-the-badge"></a>
<a href="https://rifat-git-dev.github.io/iot-next-app/"><img alt="Open the web app" height="42" src="https://img.shields.io/badge/Open-iPhone%2C%20iPad%20and%20web%20app-D21F2F?style=for-the-badge"></a>

<br><br>

[Why](#why-it-exists) &nbsp;•&nbsp; [Features](#features) &nbsp;•&nbsp; [How it works](#how-it-works) &nbsp;•&nbsp; [Screenshots](#screenshots) &nbsp;•&nbsp; [Quick start](#quick-start) &nbsp;•&nbsp; [Download](#download) &nbsp;•&nbsp; [Test results](#test-results) &nbsp;•&nbsp; [Security](#security) &nbsp;•&nbsp; [Limits](#known-limits) &nbsp;•&nbsp; [Developer](#developer)

<br>

<table>
<tr>
<td align="center" width="150"><h3>309</h3>parts with wiring</td>
<td align="center" width="150"><h3>34</h3>boards</td>
<td align="center" width="150"><h3>21</h3>student projects</td>
<td align="center" width="150"><h3>23</h3>guided missions</td>
<td align="center" width="150"><h3>15</h3>languages</td>
</tr>
</table>

</div>

---

## Why it exists

A student has a good idea: a car that avoids walls, a lamp that knows when it is dark, an alarm for gas in the kitchen. Then the trouble starts. Which parts? Which pin? Why does the computer not see the board? Most tools expect you to know the answers already.

**IoT NEXT starts from the idea.** You say what should happen and see it working on the screen within seconds. When you own the parts, it guides you through the cable, the driver and the upload, and tells you clearly when the board is connected.

---

## Features

### 💡 Create

| Feature | What you get |
|---|---|
| **Say it, get it** | One sentence becomes parts, wiring, code and a running board. The helper lives on your device |
| **3D bench** | Turn the board, follow each wire, press the buttons, warm up the sensor. Signals travel along the wires while the program runs |
| **Five ways to write** | C, C++, Python, JavaScript or blocks. Python, JavaScript and blocks are turned into C++ for the real board |
| **Coding on a phone** | Change a program by tapping steps and picking values. The keyboard is a choice, not a must |
| **Old and new hardware** | From the ATmega8 to the ESP32-P4 and Pico 2. A built-in guide says which chips need another tool |

### 🎓 Learn

| Feature | What you get |
|---|---|
| **Guidebook** | Short missions that react to what you do, with project ideas and answers to common questions |
| **Student projects** | Ready ideas for school, college and university, each with parts, wiring, code and points for your report |
| **Project report** | One button writes up your project: what it does, components, wiring, how it works, what you tested and the program. Add your own words, pick any of the 15 languages and one of three fonts (Times New Roman, Calibri or Georgia in English), then save it as a Word file or PDF |
| **Your language** | English, বাংলা, हिन्दी, اردو, العربية, Español, Français, Italiano, 中文, 日本語, 한국어, Русский, Filipino, ไทย, Latina |

### 🕹️ Operate

| Feature | What you get |
|---|---|
| **Control panel** | Switches, sliders, meters and a robot joystick, on the screen, over a cable or over WiFi |
| **Control anything** | A fan, a TV, a pump, or a machine nobody has papers for: relay, infrared, radio and serial, step by step |
| **Camera** | Notices movement, a colour, a QR code, darkness or a flicker, and can switch something. Pictures stay on the device |
| **Alerts and care** | Warnings for gas, heat, smoke or an open door, signs of a worn-out sensor, and a maintenance list |
| **Drones** | Design a sky show with hundreds of drones, practise flying, and steer a Tello |

### 🔐 Protect

| Feature | What you get |
|---|---|
| **Vault** | AES-256 locks your projects. Without the password nobody can open them |
| **Protected WiFi link** | Three stages between the app and your board: fresh keys, encryption, signed and numbered messages |
| **Private by design** | No account, no tracking, no ads. Nothing leaves your device on its own |

---

## How it works

```mermaid
flowchart LR
    A["💬 Your sentence"] --> B["🔩 Parts and pins"]
    B --> C["🧊 Wires in 3D"]
    C --> D["📝 Program"]
    D --> E["▶️ Runs on the screen"]
    E -->|works| F["🔌 Real board by USB"]
    E -->|not yet| D
    F --> G["🕹️ Control panel<br>by cable or WiFi"]
```

---

## Screenshots

| Start with a sentence | See it work |
|:-:|:-:|
| <img src="docs/img/start.png" alt="Start screen" width="100%"> | <img src="docs/img/build.png" alt="Steps, 3D board and sensors" width="100%"> |
| **Snap blocks together** | **Pick from the parts shelf** |
| <img src="docs/img/blocks.png" alt="Blocks editor" width="100%"> | <img src="docs/img/parts.png" alt="Parts with 3D pictures" width="100%"> |
| **Operate what you built** | **Design a drone show** |
| <img src="docs/img/operate.png" alt="Control panel with switches and meters" width="100%"> | <img src="docs/img/drones.png" alt="A heart made of 200 drones" width="100%"> |

### More features

| Write code with help | Let the camera watch |
|:-:|:-:|
| <img src="docs/img/code.png" alt="Code editor beside the 3D board" width="100%"> | <img src="docs/img/camera.png" alt="Camera that notices movement" width="100%"> |
| **Control any device** | **Learn with missions** |
| <img src="docs/img/control.png" alt="Steps to control a fan, TV or pump" width="100%"> | <img src="docs/img/guide.png" alt="Guidebook with missions" width="100%"> |
| **Write the report** | **Send it to a real board** |
| <img src="docs/img/report.png" alt="Project report with components, wiring and a 3D picture" width="100%"> | <img src="docs/img/device.png" alt="Checking the program for a real board" width="100%"> |

### On every device

<div align="center">

<img src="docs/devices.png" alt="IoT NEXT on a computer, a tablet and a phone" width="100%">

Windows, Linux, Android, and a web app for iPhone and iPad

<br>

| Start | Build | Operate | Learn | Fly |
|:-:|:-:|:-:|:-:|:-:|
| <img src="docs/img/phone-start.png" alt="Start on a phone" width="100%"> | <img src="docs/img/phone-build.png" alt="Build on a phone" width="100%"> | <img src="docs/img/phone-operate.png" alt="Operate on a phone" width="100%"> | <img src="docs/img/phone-guide.png" alt="Guidebook on a phone" width="100%"> | <img src="docs/img/phone-drones.png" alt="Drones on a phone" width="100%"> |

</div>

---

## Quick start

No parts, no cable and no account needed.

1. Open the app and type **turn on a lamp when it gets dark**.
2. Press **Make it**, then **Look inside**.
3. Move the **Light** slider down. The relay switches and the lamp goes on.
4. Change the number 30 in the steps and watch what happens.

---

## Download

| For | File | Size | How |
|---|---|--:|---|
| Windows, installer | [**IoT-NEXT-0.1.0-windows-setup.exe**](https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-windows-setup.exe) | 128&nbsp;MB | Start the file. Windows 10 or 11, 64 bit |
| Windows, without installing | [**IoT-NEXT-0.1.0-windows-portable.exe**](https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-windows-portable.exe) | 117&nbsp;MB | Runs from any folder or a USB stick |
| Linux, any | [**IoT-NEXT-0.1.0-linux-x86_64.AppImage**](https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-linux-x86_64.AppImage) | 134&nbsp;MB | Allow it to run, then open it |
| Linux, Debian and Ubuntu | [**IoT-NEXT-0.1.0-linux-amd64.deb**](https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-linux-amd64.deb) | 108&nbsp;MB | Open it with the package installer |
| Android | [**IoT-NEXT-0.1.0-android.apk**](https://github.com/rifat-git-dev/iot-next-app/releases/download/v0.1.0/IoT-NEXT-0.1.0-android.apk) | 11&nbsp;MB | Allow the installation from your browser when Android asks |

Windows may say that it does not know the publisher, because the app has no paid certificate yet. Download it only from this page and compare its fingerprint below. If the fingerprint matches, choose **More info** and **Run anyway**.

<details>
<summary><b>Fingerprints (SHA-256)</b></summary>

```
a21bc012ffcded1967286bf44ac34aeb72c660935cf48c774b9d6fbe1e9eac70  IoT-NEXT-0.1.0-windows-setup.exe
038f2ace20f0e538d08b2a47bdcf727e6ee098c7e9b991f5d8919ab6170f9e90  IoT-NEXT-0.1.0-windows-portable.exe
a89da2e53388a0a19cbe49b848674bc111d1f17c93575e3562711746d4d628b1  IoT-NEXT-0.1.0-linux-x86_64.AppImage
5a4ffb8c6fc089931abd2a99a40822e3847bfce3009b9609e55555be30b35e19  IoT-NEXT-0.1.0-linux-amd64.deb
1b337a06b5bbad4025777ccfea8e657e644e76e32b667d138174c9b370ffb65e  IoT-NEXT-0.1.0-android.apk
```

On Windows: `Get-FileHash file.exe`. On Linux: `sha256sum file`.

</details>

**iPhone and iPad:** open the [web app](https://rifat-git-dev.github.io/iot-next-app/) in Safari, tap Share, then **Add to Home Screen**. It works offline after the first visit. The same link works in every new browser.

**Uploads to a real board** need the Windows or Linux app. Phones and tablets use your computer for that. There is no Mac version yet.

**From a phone to a board:** open **Settings** in the desktop app, switch on **Use it from my phone**, open the address it shows on the phone and type the six digits. The phone talks to your computer over the home WiFi, encrypted.

---

## Test results

These numbers come from automatic tests of this version.

| Checked | Result |
|---|---|
| **Programs for real boards** | 1,510 of 1,510 compiled with the original compilers, for 18 boards from the Uno to the ESP32-P4 and Pico 2 |
| **Core, helper and languages** | 1,099 of 1,099 checks passed |
| **Attacks on the app, the vault, the bridge and the board link** | 39 of 39 checks passed |
| **Every screen in Chrome** | 17 of 17 steps on a computer, 3 of 3 on a phone |
| **Every screen in the engine of Safari** | iPhone and iPad sizes, upright and sideways, all passed |
| **Packed apps** | Windows: 9 of 9 checks. Linux: starts on Ubuntu 24.04. Android 15 emulator: built a project and saved a report |
| **Offline** | Reloaded without a network and kept working. No request left the computer during the tests |

---

## Security

| Layer | What it does |
|---|---|
| **Vault** | Your password becomes a key through 600,000 rounds of PBKDF2, and AES-256-GCM locks each project |
| **Link to your board** | Fresh keys at each start, encrypted orders and readings, and a signature with a number that only rises. A copied order is worth nothing, and you get a warning when somebody tries |
| **Lost connection** | Motors stop within a second and the board looks for the network again. You can give it a second network |
| **Home bridge** | TLS, a six-digit code, a lock after five wrong tries, and no access from other websites |
| **Drones** | A Tello comes without a password. IoT NEXT can give it one, and warns when its answers do not fit |

No program can promise that it can never be hacked. If you find a weakness, please write to [msrifat1@gmail.com](mailto:msrifat1@gmail.com) before you publish it.

---

## Known limits

- **Not tried on real hardware yet.** The programs were translated by the real compilers and ran on the virtual board, but no board, camera, Tello or Crazyflie was connected during the tests.
- **Phones and tablets:** Android ran on an emulator, iPhone and iPad in the engine of Safari. No real phone or tablet was used. The Mac version has not been built.
- **Phones cannot upload over USB.** The phone uses your computer for that.
- **Very special parts**, such as scanning lasers, 60 GHz radar, Dynamixel servos or FOC motor control, need one more library. FPGAs, PIC, 8051 and Linux boards such as the Raspberry Pi 5 need their own tools. The app says so.
- **Translations** still need a check by native readers. Missions, part names and descriptions and the helper are in English, and so are the sentences you type.
- **Danger sensors are for learning.** They do not replace a certified smoke or gas alarm.
- **Orders to a camera board** are protected by your WiFi password only, not by the three stages.

---

## Developer

<table><tr>
<td width="150"><img src="docs/maker.jpg" alt="Md Shahriar Rifat" width="130"></td>
<td><h3>Md Shahriar Rifat</h3>Designer and developer of IoT NEXT<br>Department of CSE, Bangladesh University<br><br><a href="https://github.com/rifat-git-dev"><img alt="GitHub: rifat-git-dev" src="https://img.shields.io/badge/GitHub-rifat--git--dev-181717?logo=github&logoColor=white"></a> <a href="mailto:msrifat1@gmail.com"><img alt="Email: msrifat1@gmail.com" src="https://img.shields.io/badge/Email-msrifat1%40gmail.com-D21F2F?logo=gmail&logoColor=white"></a><br><br>msrifat1@gmail.com</td>
</tr></table>

## Licence

© 2026 Md Shahriar Rifat. **All rights reserved.** You may use the released apps free of charge. The source code is not public. You may not copy, change, publish or sell the app or its design without written permission. What you build with IoT NEXT belongs to you. The full text is in [LICENSE](LICENSE), and the open-source parts inside are listed in [THIRD-PARTY.md](THIRD-PARTY.md).

IoT NEXT is an independent project and is not affiliated with Arduino. Product names belong to their owners.

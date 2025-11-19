# Logitech Z407 Web Controller

A standalone, single-file web application that acts as a virtual remote for Logitech Z407 Bluetooth computer speakers. It uses the **Web Bluetooth API** to reverse-engineer the protocol used by the physical dial.

# You can use it here: https://dansleboby.github.io/z407/

## Features
* 🎛 **Virtual Dial:** Controls Volume and Play/Pause.
* 🔊 **Bass Mode:** Click the center of the dial to toggle between Volume (Blue) and Bass (Purple) modes.
* 🔌 **Input Switching:** One-click switching between Bluetooth, AUX, and USB inputs.
* ⚙️ **System Controls:** Trigger Bluetooth Pairing mode or Factory Reset.
* 🐛 **Debug Console:** View raw TX/RX hex values for debugging BLE traffic.

## Requirements
* **Hardware:** Logitech Z407 Speakers.
* **Browser:** Chrome, Edge, or Opera (Desktop or Android). *Firefox and Safari (iOS) are not supported due to lack of Web Bluetooth support.*
* **Connection:** The page must be served over **HTTPS** or run from `localhost`. You can also simply save the file locally and open it in Chrome.

## How to Use
1.  **Disconnect the original dial:** Remove the batteries from the physical Logitech dial (the speaker only accepts one BLE connection at a time).
2.  Open `z407_remote.html` in a supported browser.
3.  Click **Find & Connect Speaker**.
4.  Select your speaker from the pairing menu.
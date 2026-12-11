# AuraBox Web Remote

An unofficial, standalone browser-based remote control for the original Divoom AuraBox pixel display and Bluetooth speaker. Designed for owners of the legacy device whose original mobile app is no longer maintained.

No installation, account, backend, external libraries or internet connection is required when running the downloaded HTML file.

## Features

- Synchronize the clock with your computer's local date and time, or set it manually.
- Switch between eight display modes: Clock, Temperature, Lamp, Music Visualizer, Forest, Party, Rainbow and Countdown.
- Turn off the LED display or choose between two brightness levels (Dim and Bright).
- Change lamp colors and switch between Celsius and Fahrenheit.
- Read and configure the alarm and sleep timer.
- Draw 10 × 10 pixel art and create animations of up to eight frames.
- Inspect and copy the Bluetooth command and response log for troubleshooting.

## Requirements

- Original Divoom AuraBox (legacy model; other Divoom models are not verified).
- A computer with Bluetooth Classic and support for the Serial Port Profile (SPP).
- Desktop Google Chrome 117 or later, with Web Serial enabled and Bluetooth permissions granted.

This project targets desktop Chrome. Safari, iPhone and Android are not supported targets. Compatibility may depend on the operating system, Bluetooth adapter and device firmware.

## Tested compatibility

- **MacBook Air (M5):** Bluetooth connection successfully tested in Google Chrome.
- **Older MacBook models:** Expected to work with compatible Bluetooth hardware, macOS and Chrome versions, but not individually tested.
- **Windows laptops:** Not tested. Compatibility is not yet confirmed.

## Quick start

1. Turn on your AuraBox and place it near your computer.
2. Open your computer's system Bluetooth settings and pair with **`AuraBox-Audio`**. This is the Bluetooth device you should connect to, despite the audio-oriented name.
3. Download `index.html` from this repository (use the Raw or Download raw file button), and open the saved file directly in Google Chrome. Do not open it in GitHub's source-code viewer.
4. Click **Connect** in the web remote.
5. In Chrome's serial-port chooser, select the Bluetooth serial port associated with **AuraBox-Audio** and confirm the connection. The exact port label can vary by operating system.
6. Click **Temperature**, then **Clock** to test the connection. Click **Sync time** to set the current local date and time.

Pairing alone does not open the control connection. Chrome must be granted access to the SPP serial port as well. The remote does not change device settings merely by opening the port.

### Optional: GitHub Pages

The application is a single static `index.html` file. A repository owner can enable GitHub Pages from the repository's Settings → Pages and publish from the root of the main branch. Open the resulting HTTPS page in a standalone desktop Chrome tab, not an embedded preview. No build step or backend is required.

## Troubleshooting

- **AuraBox-Audio is missing:** Make sure the device is powered on and in pairing mode, and Bluetooth is enabled before opening Chrome. Close other AuraBox apps and remote tabs, then restart Chrome if necessary.
- **No serial port in Chrome:** Confirm that the system exposes an SPP serial service, not just an audio connection. In **How to connect**, try **Show all ports** and choose only the port associated with AuraBox-Audio.
- **The display is dark:** Select Dim or Bright to turn the display back on.
- **Commands seem to have no effect:** Open **Command log**. TX indicates a write to the port, not necessarily execution by the device. RX shows incoming responses. Check the physical display to confirm changes.
- **Connection lost:** Reconnect through the Connect button after checking the Bluetooth connection.

## How it works

The remote uses the Web Serial API over Bluetooth Classic RFCOMM/SPP (service UUID `00001101-0000-1000-8000-00805F9B34FB`). It does not use the Web Bluetooth BLE/GATT API.

The protocol was reconstructed from the legacy Android AuraBox app version 2.10 (package `com.cheerchip.aurabox1`, build 30). The command encoder, response parser, interface and illustrations are contained in `index.html`. The original APK is not distributed with this project.

Reference: [Chrome: Web Serial over Bluetooth Classic](https://developer.chrome.com/blog/serial-over-bluetooth).

## Privacy and limitations

The remote runs locally in your browser, communicates directly with the selected serial port and does not send data to a remote server. The log is held in the current browser tab. No music playback control, phone notification integration or firmware updates are included.

The English release preserves the command encoding and transport logic of the original web remote. JavaScript syntax and packet equivalence have been checked; end-to-end behavior across physical devices and firmware versions is not guaranteed. Please report your OS, Chrome version, device model and relevant command log when reporting an issue. Remove any private information from logs before posting them publicly.

## Disclaimer

This is an independent, unofficial project. It is not affiliated with, endorsed by or supported by Divoom. Divoom and AuraBox are used solely to identify compatible hardware.

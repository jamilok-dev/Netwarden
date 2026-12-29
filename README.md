<p align="center"><img src="images/logo.png" width="120" alt="Netwarden logo"></p>
<h1 align="center">Netwarden</h1>
<p align="center">Control your Huawei EchoLife HG8546M router from a Windows PC or an Android phone.</p>
<p align="center">
  <a href="https://github.com/jamilok-dev/Netwarden/releases/latest/download/Netwarden.exe"><b>Download for Windows</b></a> ·
  <a href="https://github.com/jamilok-dev/Netwarden/releases/latest/download/Netwarden.apk"><b>Download for Android</b></a>
</p>

<p align="center"><img src="images/android-qr.svg" width="180" alt="QR code that downloads the Android app"><br>Scan with an Android phone to download the app</p>

<p align="center"><img src="images/phones.png" alt="Home, Devices and Parental on a phone"></p>

## What it does

**Devices**
- See who is connected, with signal strength, and give each device a name
- Block or unblock a device with one tap
- Cut the internet for everyone else with one button
- Allow approved devices only, and get an alert when a new device joins

**Wi-Fi**
- Change the Wi-Fi name and password, or share them with a QR code
- Guest Wi-Fi, a Wi-Fi timer and a speed limit for the whole Wi-Fi
- Data used today, yesterday and this month

**Speed**
- Live download and upload of all devices together, with Wi-Fi and cable apart
- On Windows also this PC's own speed next to the total: `12.3 / 24.6` means this PC / all devices
- The same on the taskbar while the window is closed or minimized, in four styles, on the left or the right

**Family**
- Adult sites are blocked for every device on the router from the first login; YouTube and news stay open, and one button switches it off
- Block chosen websites
- Cut the internet at set hours for chosen devices

**Router**
- Speed test, connection check and fibre line health
- Restart the router and change its login password

Light and dark theme. English, Urdu and Roman Urdu. Android also has a fingerprint lock and a home screen widget.

<p align="center"><img src="images/tour.gif" width="300" alt="A short tour of the app"></p>

| Light | Dark |
|---|---|
| ![Devices on a PC, light theme](images/pc-light.png) | ![Devices on a PC, dark theme](images/pc-dark.png) |

The speed on the Windows taskbar, in its four styles:

<p align="center"><img src="images/taskbar.png" width="620" alt="The four styles of the speed on the taskbar, light and dark"></p>

The pictures show sample devices and numbers.

## Install

**Windows:** download `Netwarden.exe` and open it. Nothing to install. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**; it appears because the app is not signed with a paid certificate.

Closing the window with the X keeps the app running, so that the speed stays on the taskbar. To end it, right-click the speed and choose **Exit**, or switch **Speed on the taskbar** off under **More**.

The app starts with Windows, next to the clock and without a window. With a saved password it also logs in by itself, only on the router that password was saved for. Switch **Start with Windows** off under **More** if you do not want this.

**Android 8 or newer:** download `Netwarden.apk`, open it and allow the installation when the phone asks.

Windows 10 also needs Microsoft's free [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/); Windows 11 has it already.

Connect to the router's own network, open the app and log in with the router's user name and password. The router's address is normally `192.168.100.1`.

When a new version is out, the app shows it on the login page and on Home, and updates itself after you agree.

## Good to know

- Made for the **Huawei EchoLife HG8546M**. Other models are not supported.
- Internet providers change this router's software, so some options may be missing on yours.
- **Block adult sites** closes porn sites, not single pictures inside other sites and apps, and it does not block ads. A device with a VPN or Private DNS goes around the filter.
- Use it only on a router you own or are allowed to manage.

## Privacy

- No account, no tracking. The app talks to your router directly.
- Your router password is saved while **Remember password** is ticked, which it is at first. It is encrypted and stays on your device. Untick it before you log in and nothing is saved.
- The app uses the internet only to look for updates (GitHub), for the speed test (Cloudflare) and for the connection check.
- **Block adult sites** is on from the first login (a router with its own name servers is left alone). While it is on, the names of the websites your network opens are looked up by [Cloudflare](https://developers.cloudflare.com/1.1.1.1/setup/). Before it switches on, the app asks those servers for one test name.

## Support

Questions and problems: open an [issue](https://github.com/jamilok-dev/Netwarden/issues).

## License

Free to use. All rights reserved. The source code is not published.

Netwarden is an independent app. It is not made by or connected with Huawei.

Developed by Jamil Anwar

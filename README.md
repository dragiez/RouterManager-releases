# Router Manager

Manage your home router from your Android phone: see who is on your Wi-Fi, pause or block devices, and keep an eye on your internet.

The goal is one app for every router, whatever its make. Only a few models have full control today, and suggestions decide which come next.

**[Download the latest version](https://github.com/dragiez/RouterManager-releases/releases/latest)** · [What's new](https://github.com/dragiez/RouterManager-releases/releases) · [Suggest something](https://github.com/dragiez/RouterManager-releases/issues/new/choose)

<p>
  <img src="images/home.png" width="24%" alt="Home screen with the live speed, fibre signal and devices online">
  <img src="images/bandwidth.png" width="24%" alt="Bandwidth monitor with the speed right now and data used per day">
  <img src="images/watchdog.png" width="24%" alt="Internet watchdog with how long the line has been up and a list of drops">
  <img src="images/tools.png" width="24%" alt="Tools, such as speed test, ping and network scan">
</p>

## Features

- **Devices:** see who is online, rename devices, block them from the Wi-Fi, or pause their internet while they stay connected
- **Access list:** block chosen devices, or allow only the ones you pick
- **Schedules:** pause or block a device at set times
- **Bandwidth monitor:** live speed, and data used per day and month
- **Internet watchdog:** how long the line has been up, a log of drops, and an alert when it goes down
- **Wi-Fi:** change its name, password, security and encryption, set how many devices can join, switch it on or off, add one for guests, find the least crowded channel, switch it off at night, or share it by QR code
- **Router:** signal and connection details, fixed IP addresses, port forwarding, UPnP, front lights and restart
- **SIM card routers:** text messages, mobile data, 4G/3G choice, data limit, balance codes and battery
- **Tools:** speed test, ping, traceroute, DNS lookup and network scan
- **Alerts** when a new device joins, **biometric sign-in**, and light, dark and colour themes

You can look around without a router: choose *Try a demo* on the first screen.

## Supported routers

You need Android 8 or newer. How much works depends on the router:

| Router | Type | Status |
| --- | --- | --- |
| **HS8145C5** | Fibre | ✅ Supported. The app is mainly developed for this model |
| **EG8141A5** | Fibre | ✅ Supported, with what its login allows |
| **"4G WiFi" portable router** (its settings page has that title, usually at `192.168.0.1`) | Portable 4G | 🧪 New, being tested |
| EG8247H5, EG8145V5, HG8145V5, HG8245H | Fibre | ❔ May work, as their settings pages are of the same kind. Not tested yet |
| Any other router | | 🛠️ Not yet. Only the tools work, such as speed test, ping and network scan |

### What each one can do

✅ in use · 🧪 built and new, still being tried on a real router · – not on this router

| | HS8145C5 | EG8141A5 | "4G WiFi" portable |
| --- | :-: | :-: | :-: |
| See, rename and block devices | ✅ | ✅ | 🧪 |
| Pause a device's internet | ✅ | ✅ | – |
| Allow only chosen devices | 🧪 | 🧪 | – |
| Schedules | 🧪 | 🧪 | 🧪 Block only |
| Live speed and data used | ✅ | ✅ | 🧪 This phone's speed, SIM data used |
| Wi-Fi name, password and device limit | 🧪 | 🧪 | 🧪 |
| Wi-Fi channel, Wi-Fi hours, front lights | 🧪 | 🧪 | – |
| Guest Wi-Fi, Wi-Fi on or off | 🧪 | 🧪 | – |
| Fixed IP addresses, port forwarding, UPnP | 🧪 | 🧪 | – |
| Fibre signal | ✅ | ✅ | – |
| Mobile signal and battery | – | – | 🧪 |
| Text messages and balance codes | – | – | 🧪 |
| Mobile data, 4G/3G/2G choice, data limit | – | – | 🧪 |
| Power saving, switch off, router password | – | – | 🧪 |
| Restart, and alerts for new devices | ✅ | ✅ | 🧪 |

The app looks at your router when you sign in and shows only what it finds there, so the same model can offer less with another provider or login.

**Yours isn't listed?** [Ask for it](https://github.com/dragiez/RouterManager-releases/issues/new?template=router.yml). Not every router can be supported, as some don't let an app control them, but knowing which ones people have is how the list grows.

## Install

1. Download the `.apk` file from the [latest release](https://github.com/dragiez/RouterManager-releases/releases/latest) on your phone.
2. Open it. The first time, Android asks you to allow installing apps from your browser or file manager.
3. Connect to your home Wi-Fi, open the app and sign in with your router's username and password.

From version 0.4.8, the app tells you when there is a new version and downloads it for you. Android always asks before it installs anything.

## Privacy

- The app talks to your router directly. There is no account, and no server that collects your data.
- Your router password stays on your phone, encrypted, and only if you choose to have it remembered.
- On the internet, it contacts GitHub to look for updates and Google's connectivity check to see whether your internet works. The tools you start yourself contact what they test: the speed test uses Cloudflare.

## Suggestions and contributions

Ideas, bug reports, requests for new routers and pull requests are welcome.

This repository holds the finished app, not its source code, so a pull request can't change the app itself. It is still a good way to improve this page, translate it, or propose something in writing. For everything else, [open an issue](https://github.com/dragiez/RouterManager-releases/issues/new/choose). See [CONTRIBUTING.md](CONTRIBUTING.md) for what helps most.

**Everything posted here is public.** Never post your router's password, and don't attach a router report.

## Good to know

Router Manager is an independent project. It is not made, endorsed or supported by any router maker or internet provider. Use it only on a router you own or are allowed to manage. It comes without a warranty.

The licences of the font, icons and QR code library it uses are in [licenses](licenses).

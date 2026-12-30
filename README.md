<div align="center">

# 📻 RAQIA Radio Apps

**Radio receivers for an inexpensive RTL-SDR USB dongle.**<br>
Hear pilots and air traffic control, see the planes around you on a map and read the messages they send:<br>
all from your own antenna, offline, in one app.

<br>

[![Download the latest RAQIA SDR Airband Scanner for Windows](https://img.shields.io/badge/⬇_Download-Latest_version_·_Windows-0369A1?style=for-the-badge)](https://raqiasdr.com/download?os=windows)
[![macOS](https://img.shields.io/badge/⬇_macOS-Apple_silicon_·_Intel-333?style=for-the-badge&logo=apple)](https://raqiasdr.com/download)
[![Linux](https://img.shields.io/badge/⬇_Linux-64--bit-333?style=for-the-badge&logo=linux&logoColor=white)](https://raqiasdr.com/download)
<br><br>

<a href="https://raqiasdr.com/updates?from=github"><img src="docs/images/email-updates-signup.png" alt="Get new versions by email" width="100%"></a>

[![Watch the video](https://img.shields.io/badge/▶_Watch_the_video_tour-0369A1?style=for-the-badge)](https://www.youtube.com/watch?v=goeztXP14rk) [![Support](https://img.shields.io/badge/💬_Report_a_problem-555?style=for-the-badge)](https://raqiasdr.com/support) [![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jeypnet/)
<br>
Windows · macOS · Linux · Android phones, tablets & TV · English · Français (Windows, macOS, Linux) · Español · 中文 · 日本語 · no install · [release notes](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/tag/airband-v1.0.28)

✅ **Works with RTL-SDR Blog V2, V3, V4 and V4 Lite, Nooelec NESDR** and every RTL-SDR with an R820T, R820T2, R828D or R860 tuner · [all receivers](#-compatible-receivers)

[![Shortwave Receiver: coming soon](https://img.shields.io/badge/Shortwave_Receiver-coming_soon-555?style=for-the-badge)](#-raqia-shortwave-receiver-coming-soon)

[![All releases](docs/images/latest-version.svg)](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-12%2B-000000?logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-64--bit-FCC624?logo=linux&logoColor=black)
![Languages](https://img.shields.io/badge/🌐-English_·_Français_·_Español_·_中文_·_日本語-0369A1)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/kg5zzb)

</div>

[![RAQIA SDR Airband Scanner: favourites and busy channels, airport buttons, live plane map, plane messages in plain words](docs/images/airband-v1-hero-free.png)](docs/images/airband-v1-hero-free.png)

---

## ✈ RAQIA SDR Airband Scanner

**Made just for airband:** a real scanner, the live plane map and plane messages in plain English, in one simple app. No plugins, no extra programs.

Three big buttons, three things to do:

| 🎧 **LISTEN** | ✈ **MAP** | ✉ **MESSAGES** |
|:---:|:---:|:---:|
| [![Listening to the airband](docs/images/listen.png)](docs/images/listen.png) | [![Planes on the map](docs/images/map.png)](docs/images/map.png) | [![Messages in plain words](docs/images/messages.png)](docs/images/messages.png) |
| A scanner for pilots and air traffic control. The channels of the airports within 50 miles are found for you. | Every plane around you with its flight, airline, altitude and speed, on an offline map. | The text messages planes send, each explained in one simple sentence. |

### What you get

| You want to… | Usually that means… | With the Airband Receiver |
|---|---|---|
| **Hear the airband** | Looking up frequencies and typing them into a scanner program | **Channels found for you**, worldwide (about 11,000 airports in 236 countries built in) |
| **Understand quiet pilots** | Turning the volume up and the hiss with it | **🎙 CLEAR VOICE**, one button: [louder, crisper voices with less hiss](#-clear-voice) |
| **See the planes** | A separate decoder program plus a map website | **Built in**: the app's own decoder and an offline map |
| **Read plane messages** | More decoder programs that print raw codes | **Built in**, ACARS, VDL2, HF and satellite, **in plain English** |
| **Use your dongle** | A free driver plus a separate USB setup tool | **Our own driver**: [a scanner almost twice as fast](#-measured-our-own-rtl-sdr-driver), and a **one-click USB setup** |
| **Use several receivers** | Deciding which one does what | **Say what you want to hear**: the app gives each receiver its job |

### ⚡ Measured: our own RTL-SDR driver

The app talks to your dongle with **its own driver**, written for scanning, instead of the standard free driver most RTL-SDR programs share. Same dongle, same PC:

| | Standard free driver | ✅ **Our driver** |
|---|:---:|:---:|
| ⚡ **Scanner**: one round over 49 channels | 0.7 s | **0.4 s, almost twice as fast** |
| 🔁 **Channel switch** | repeats every tuner setting | **only what changed: 26 ms** |
| 🧹 **Leftover sound from the last channel** | 38 ms | **none** |
| 🛡 **Channel and volume changes without an error** | — | **1000 in a row** |
| 🔗 **How the signal reaches the app** | through a helper program | **directly** |
| 🪶 **Programs running · memory** | 3 · about 200 MB | **1 · about 170 MB** |

Works with the **RTL-SDR Blog V2, V3 and V4** (with the V4's own tuner setup built in), **Nooelec NESDR** and every dongle with an R820T, R820T2, R828D or R860 tuner.

**[→ See the full comparison and how it works](docs/airband-driver.md)**

### 🎙 CLEAR VOICE

One button makes pilots easier to understand. It was tuned by ear on real pilot recordings:

- 🔊 **Louder:** quiet pilots come up to the same loudness as the tower, and soft words come up close to loud ones.
- ✨ **Crisper:** the consonants in call signs and numbers stand out.
- 🌫 **Less hiss:** the hiss is turned down gently, without the robotic sound strong noise removal leaves behind.
- 🛡 **Never crackles:** a limiter keeps loud voices clean, and an empty channel's hiss is never turned up.

### Two receivers? See and hear at once

| ✈🎧 **MAP + VOICE** | ✈✉ **MAP + MESSAGES** |
|:---:|:---:|
| [![Scanner and map side by side](docs/images/map-voice.png)](docs/images/map-voice.png) | [![Map and messages side by side](docs/images/map-messages.png)](docs/images/map-messages.png) |
| The scanner on the left, the planes on the right. | The planes and their messages, both live. |

### New in 1.0.28

- **Airport information (ATIS) is shorter and clearer.** The weather is said once, in plain words, and only the rest of the message follows, such as the runways in use and closed taxiways.

### New in 1.0.27

- **Now in French.** Click the language button at the top right and choose Français.
- **Messages that read like sentences.** Load sheets, flight plan notices, airport information and texts to the pilots are easier to read, with aviation short words written out: RWY becomes RUNWAY.
- **More planes on World.** Planes that give their position in an ACARS, VDL2 or HF message you receive take their place on the globe.
- **Mute button.** One click turns the sound off, another brings it back at the same volume.
- **Edit any channel.** Click the pencil next to a channel to change its frequency or its name, and go back to the original whenever you want.

### New in 1.0.26

- **Point your satellite antenna, step by step.** A new page shows where to aim, with a live bar and beeps that follow the satellite's signal. Needs a 1.5 GHz antenna with a view of the sky.
- **More planes on World.** The planes you receive yourself are on the globe too, including those that give their position in HF, ACARS and VDL2 messages. The total number of planes is shown at the top.
- **World opens from the messages screen** as well as from the map.
- **Less work for the processor** with Airspy and SDRplay receivers, while scanning voice channels, and while the window is minimized. Listening, messages and emergency alerts go on.

### New in 1.0.25

- **World.** A globe with the planes RAQIA users are sharing right now: turn it, zoom in and click a plane to see what it is. Choose what you see: planes, paths, names, airports and busy areas.
- **Feeders keep the full version.** Share your planes with the RAQIA community and every feature stays on after your first 30 days, for as long as you share and for 48 hours after your last planes. It switches on by itself.
- **Receivers come back by themselves** when a dongle stops answering or is unplugged and plugged in again.
- **New dongle on Windows?** RAQIA shows which one still needs its driver, even while your other receivers are working.
- **Less work for the processor** while you listen.
- **My station:** zoom and move your coverage map.
- **The map stays on the screen** when no planes are heard, and routes stay quick when you zoom in.
- **Clearer plane types:** only real jets carry the JET tag; small propeller planes are marked GA.
- **Tidier on small screens:** everything keeps its place when the window is narrow.

### New in 1.0.24
- **Lines on the map, your way:** one setting in the Map menu, with Off, Short trails or Full routes. Off means a clean map.
- **A line for one plane only:** click a plane, then show or hide its line on its card.
- **Lighter on the processor** with a big or full-screen map.
- **Rare planes:** click one in My station to look it up.

### New in 1.0.23
- **HF messages from planes far out at sea**, with their positions on the map. Needs a receiver that covers HF and a long wire antenna.
- **Satellite messages (beta):** read what airlines and controllers send to planes by Inmarsat satellite. Needs a 1.5 GHz antenna with a view of the sky.
- **Plane routes:** click a plane to see where it comes from and where it is going, or keep its line on the map.
- **My station:** a page about your own reception, with how far you hear, your records and today's rare planes.
- **One receiver or several, each with its own job:** voice, map, ACARS, VDL2, HF or satellite, in any mix of brands. Give each one a name.
- **Wide receivers hear more at once:** Airspy, HackRF, HydraSDR and SDRplay can watch many voice channels together.
- **More in plain words:** air traffic control messages, position reports and engine reports.
- **CLEAR VOICE for each channel**, full screen, planes on the ground, and borders you can drag.

### New in 1.0.22
- **RTL-SDR Blog V4 Lite (V4L) support:** the app recognises this dongle and tunes it correctly. After updating, press **Optimize** once.
- **SDRplay RSPduo: more plane messages near strong FM stations**, with the built-in FM broadcast filter switched on.
- **The right airline on more messages** from Delta (NW) and UPS (UP).
- **SDRplay: a shorter, clearer log** when the receiver reports overload.

### New in 1.0.21
- **Airspy and HydraSDR: planes on the map**, after a timing fix in the sample-rate conversion. Thanks to Joe I7IYE.
- **Mac: smooth trackpad zoom and pinch to zoom.** Thanks to Elie Mimoun.
- **SDRplay: automatic protection against very strong signals.** Thanks to Michele IU3NAP.
- **Readable messages menu** (thanks to maerijoe) and **no more false lines across the map** (thanks to Axpelle).
- **Linux installer (.deb) for Ubuntu, Debian and Linux Mint**, with a menu entry and the receiver permission set up for you. Thanks to Alex Handre.

### New in 1.0.20
- **Military planes, worldwide:** recognised from the aircraft database, national air-force address blocks and military call signs. **Map ▾ → Show** switches between **All**, **Civil only** and **Military only**; the top line shows how many planes are left, like "12 of 85 planes".
- **Choose your messages:** **ACARS and VDL2**, **ACARS only** or **VDL2 only**. With both, each gets at least 40% of the time, so a busy VDL2 channel no longer crowds out ACARS.
- **RSPduo:** the antenna you pick in the **Dongles** window is kept.
- **Better plane reception on R820T dongles:** gain steps and settings now match the standard RTL-SDR driver.
- **HydraSDR RFOne (beta)** and **macOS 12 Monterey** support.

### New in 1.0.19
- **SDRplay receivers are found after a restart:** if the SDRplay service starts after RAQIA, the receiver now appears by itself as soon as the service answers.
- **Airspy on Windows:** works on more computers (the Microsoft runtime it needs is now included), offers **Set up dongle** when the driver is missing, and says when another program is using it.
- **Clearer top line:** "No receiver found" is shown next to where the planes come from.

### New in 1.0.18: the RAQIA Community
- **See planes from all over the world:** RAQIA users share the planes their receivers hear, and everyone sees them on the map around their location, with or without a receiver of their own (**Map ▾ → Planes from → RAQIA community**).
- **Mix your plane sources:** **My dongle**, **My home receiver** and **RAQIA community**, in any combination.
- **Share your planes:** get a free feeder key at [raqiasdr.com/community](https://raqiasdr.com/community) and paste it in **Map ▾ → Share my planes**.

### New in 1.0.17
- **Messages buttons always in view:** **Hide link tests** and **Clear** stay visible at every window size, also with two receivers.
- **The map stays on in MAP + VOICE:** with two receivers, the plane map no longer goes blank after two quiet minutes.

### New in 1.0.16
- **Planes from your own ADS-B feeder.** Already running readsb, dump1090, PiAware / FlightAware or ultrafeeder at home? **Map ▾ → Planes from** shows its planes on the map, with no dongle needed in this computer.
- **Range rings on the map:** circles at round distances around your location, labelled in nautical miles (**Map ▾ → Range rings**).
- **Plane messages in your language:** the plain-word explanations now follow the app's language (Spanish, Japanese, Chinese and English).
- **Sort by frequency:** a new tick box in the channel list.

### New in 1.0.15
- **HackRF One: the plane map now works.** Planes now appear on the map with a HackRF One too.
- **Two receivers, one busy: no more cut-off voices.** When a second receiver is in use by another program, the working receiver keeps playing instead of restarting every few seconds.
- **More channels for Mauritius (FIMP):** light aircraft, coast guard rescue helicopters and Mauritius Centre.

### New in 1.0.12: a better plane map
- **Colours by altitude:** low planes orange, the highest purple, with a small Low–High scale. **Map ▾** switches back to colours by type.
- **Short tags, full card on demand:** each plane shows its flight and altitude; point at it for everything we know, click to keep the card open. Tags can also be Full or Off.
- **Helicopters you can spot,** drawn from above with a turning rotor, and **trails** behind every plane.
- **Emergency alerts:** a plane squawking 7500, 7600 or 7700 turns red, a banner says what the code means, and the app beeps once.
- **Change your own frequencies** with the ✎ button. Also in **Android 1.0.11**.
- Thanks to Axpelle for suggesting these.

### New in 1.0.11
- **📻 Airspy receivers stay on:** on Windows, an Airspy R2 or Mini that was already running no longer makes the radio restart.
- **Optimize no longer closes the app:** it re-tunes the receivers that are already running. Also in **Android 1.0.10**.

### New in 1.0.10
- **🏷 A new name: RAQIA SDR Airband Scanner** (it was KG5ZZB SDR Airband Receiver). Same app; your settings and full-version key carry over. New website: [raqiasdr.com](https://raqiasdr.com).

### New in 1.0.9
- **🎧 A much cleaner CLEAR VOICE:** the hiss between words is almost gone, even on weak, distant planes, and voices stay natural.
- **➕ Add your own frequencies** to the channel list (25 kHz and 8.33 kHz), marked MINE.
- **📻 HackRF One support (beta).**
- **Squelch on the S-meter scale**, the version number in the window title, and status messages you can select and copy.
- **📱📺 Android 1.0.9 (RAQIA Airband):** the new CLEAR VOICE and your own frequencies on phones, tablets and Android TV too.

### New in 1.0.7
- **✉ Message cards that say what each message is:** long messages sent in several parts are joined into one card, with one card per flight.
- **📡 See what the receiver is listening to:** ACARS or VDL2, with their frequencies; long messages now arrive whole.
- **📶 Signal strength on every message,** and message text you can select and copy.
- **🛡 Automatic protection against very strong nearby stations,** with a plain-words tip when only hardware can help.

### Everything it does
- **📻 A real scanner, made simple:** SCAN, HOLD, SKIP, MONITOR and DELAY work like a handheld scanner.
- **★ Favourites and BUSY channels:** the app learns which channels talk the most, keeps them right after your favourites and gives them priority when two talk at once.
- **Airport buttons:** scan or skip a whole airport, Approach & Center, or the small airports (off by default) in one click.
- **Complete channel lists:** FAA data in the US and about 11,000 airports in 236 countries worldwide, "Scan ★ starred + BUSY only", optional recorded weather, and a list that never jumps while you use it.
- **🎙 Clear voice, no bang:** the sound fades in smoothly when someone starts talking, and CLEAR VOICE also turns down electrical spike noise.
- **✉ Plane messages anyone can read:** a short key explains the arrows and badges, position reports say how far and how high the plane is, airports show their name and city, times are in your own clock, and more than 1,100 airline names are built in.
- **🕒 See how fresh the data is:** every message, plane and map label shows when it was heard ("now", "12 s ago"); planes and messages stay for 30 minutes when you switch screens.
- **✈ Planes your way:** airline badges, a colour and an icon for each kind of aircraft (airliner, private jet, small plane, helicopter, military), radar-style labels, lines for one plane or for all of them.
- **📍 Your exact spot:** your town, coordinates from Google Maps, or your grid locator.
- **⚙ Optimize:** tests every gain setting with your antenna and keeps the best one.
- **🌐 Five languages on Windows, macOS and Linux:** English, Français, Español, 中文 and 日本語. The app picks your computer's language; switch any time with the 🌐 button.

  | Español | 中文 | 日本語 |
  |:---:|:---:|:---:|
  | [![Español](docs/images/listen-es.png)](docs/images/listen-es.png) | [![中文](docs/images/listen-zh.png)](docs/images/listen-zh.png) | [![日本語](docs/images/listen-ja.png)](docs/images/listen-ja.png) |
- **📻 RTL-SDR, SDRplay, Airspy and HackRF:** RTL-SDR dongles with R820T/R820T2/R828D/R860 tuners, plus SDRplay RSP1A/1B/2/duo/dx, Airspy R2/Mini, HackRF One and HydraSDR RFOne (beta). Windows, macOS and Linux get the same features.

Earlier versions: see the [release notes](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases).

[![Get new versions by email](docs/images/email-updates-signup.png)](https://raqiasdr.com/updates?from=github)

### ⬇ Downloads for every system

| System | Version | Download |
|---|---|---|
| 🪟 **Windows 10 / 11** (64-bit) | **1.0.28** | **[RAQIA-SDR-Airband-Scanner-1.0.28-windows-x64.zip](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.28/RAQIA-SDR-Airband-Scanner-1.0.28-windows-x64.zip)** |
| 🍎 **macOS** 12+, Apple silicon (M1–M4) | **1.0.28** | **[RAQIA-SDR-Airband-Scanner-1.0.28-macos-arm64.zip](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.28/RAQIA-SDR-Airband-Scanner-1.0.28-macos-arm64.zip)** |
| 🍎 **macOS** 12+, Intel | **1.0.28** | **[RAQIA-SDR-Airband-Scanner-1.0.28-macos-x64.zip](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.28/RAQIA-SDR-Airband-Scanner-1.0.28-macos-x64.zip)** |
| 🐧 **Linux** 64-bit, with a desktop | **1.0.28** | **[RAQIA-SDR-Airband-Scanner-1.0.28-linux-x64.tar.gz](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.28/RAQIA-SDR-Airband-Scanner-1.0.28-linux-x64.tar.gz)** |
| 🐧 **Ubuntu, Debian, Linux Mint** (64-bit): installer | **1.0.28** | **[raqia-sdr-airband-scanner_1.0.28_amd64.deb](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-v1.0.28/raqia-sdr-airband-scanner_1.0.28_amd64.deb)** |
| 🍓 **Raspberry Pi 4 and 5**, 64-bit Raspberry Pi OS with a desktop: installer | **1.0.28 beta 1** | **[raqia-sdr-airband-scanner_1.0.28-beta1_arm64.deb](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-pi-v1.0.28-beta1/raqia-sdr-airband-scanner_1.0.28-beta1_arm64.deb)** |
| 📱📺 **Android** 8.0+: phone, tablet or Android TV, with USB | **1.0.20** | **[RAQIA-Airband-Android-1.0.20.apk](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-android-v1.0.20/RAQIA-Airband-Android-1.0.20.apk)** |

- **Windows:** unzip the whole folder and run `RAQIA-SDR-Airband-Scanner.exe`. A brand-new dongle: press **🔧 Set up dongle** once. If Windows says "Windows protected your PC", click **More info → Run anyway**.
- **Mac:** move the app to Applications and open it. The app is signed and notarized by Apple; macOS asks once to confirm it was downloaded from the internet: click **Open**.
- **Linux:** copy the included udev rule once so your user can open the dongle; steps in `README-LINUX.txt` inside the archive.
- **Android:** one app for phones, tablets (sideways layout) and Android TV / Google TV. Needs an RTL-SDR with an R820T, R820T2, R828D or R860 tuner and a USB OTG adapter; SDRplay, Airspy and HackRF work on the desktop versions only. Every feature for the first 30 days; after that Listen and the plane map keep working. No account, ads or analytics: it goes online only for the street map and to check a full-version key. Install steps below.
- **The scanner and the plane map keep working for good.** For the first 30 days every extra is switched on too; after that, CLEAR VOICE, HOLD, MONITOR, DELAY and plane messages are an optional upgrade inside the app.

#### 📱 Installing on Android (about one minute, only the first time)
Apps downloaded from a website instead of the Google Play Store need a few extra taps. This is Android's normal safety step for every such app.

1. On the phone or tablet, tap **[RAQIA-Airband-Android-1.0.20.apk](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases/download/airband-android-v1.0.20/RAQIA-Airband-Android-1.0.20.apk)**. If the browser warns that the file might be harmful, tap **Download anyway**.
2. When the download finishes, tap it (in the notification, or open **Files → Downloads** and tap the file).
3. Android says your browser isn't allowed to install apps. Tap **Settings**, switch on **Allow from this source**, then tap the back arrow and tap **Install**.
4. Google Play Protect may ask to scan the app. Tap **Scan app** and wait a few seconds (or tap **More details → Install anyway**). Then tap **Open**.
5. In the app, tap **Use my location** (or **Search for a city**).
6. Plug in the dongle with the USB OTG adapter. When Android asks whether **RAQIA Airband** may use the USB device, tap **OK**.

Updating later: tap the new `.apk` and **Install**; steps 3 and 4 are usually not needed again and your settings stay.
**Android TV / Google TV:** install a downloader app from the TV's app store (or copy the `.apk` to a USB stick), open the `.apk` with it, allow that app to install unknown apps when the TV asks, then start **RAQIA Airband** from the home screen and plug the dongle into the TV's USB port.

All versions: [Releases](https://github.com/jeypnet/KG5ZZB-Radio-Apps/releases).

[![Get new versions by email](docs/images/email-updates-signup.png)](https://raqiasdr.com/updates?from=github)

### 📻 Compatible receivers

| Receiver | Models | Notes |
|---|---|---|
| **RTL-SDR dongles** with an R820T, R820T2, R828D or R860 tuner | Nooelec NESDR SMArt v4 / v5, NESDR Mini 2+, NESDR Nano 2+ / 3 · RTL-SDR Blog V2, V3, V4 and V4 Lite · other RTL2832U sticks with these tuners | Our own driver from 0.8.0. One-click USB setup on Windows. |
| **SDRplay** | RSP1, RSP1A, RSP1B, RSP2, RSP2pro, RSPduo (both tuners at once), RSPdx, RSPdx-R2 | **BETA**, from 0.7.0. Install the free SDRplay API from [sdrplay.com](https://www.sdrplay.com/api/) first (SDRuno users already have it). |
| **Airspy** | Airspy R2, Airspy Mini | **BETA**, from 0.7.0. |
| **HackRF** | HackRF One | **BETA**, from 1.0.9. Our own driver; one-click USB setup on Windows. |
| **HydraSDR** | HydraSDR RFOne | **BETA**, from 1.0.20. Included on Windows; on Mac and Linux install the HydraSDR host tools first. |
| Not supported | Very old RTL-SDR sticks with an E4000, FC0012, FC0013 or FC2580 tuner (for example the NESDR XTR) | |

**Antennas:** a simple dipole or whip for the airband (118–137 MHz) and a 1090 MHz antenna for planes. With two receivers, give each one its own antenna; the app finds which is which.

---

## 📻 RAQIA Shortwave Receiver (coming soon)

**Worldwide shortwave (HF, 2–26 MHz) with the same dongle**: broadcasts from around the world, weather charts, ship warnings, time stations and the famous spy and mystery stations. Pick your country once; everything else is automatic.

### 🎙 VOICE: broadcasts that are on the air *now*
- A built-in **worldwide schedule** (about 7,900 shortwave broadcasts) plus the **DRM** digital schedule. The scanner only visits what is on the air at this minute, on bands that are open at this hour where you are; no time is wasted on empty frequencies.
- Broadcasts aimed at your part of the world come first; the big international stations are listed wherever they can be heard.
- **SCAN on/off**, ◀◀ ▶▶, MONITOR, squelch, and a stay time per station. It learns what you actually hear at your location.

### 🔇 Noise filters: clear audio from a noisy band
Shortwave is full of hiss, whistles, buzz and clicks, and a desktop PC next to the antenna adds its own. The receiver attacks each of them separately, **on your PC, offline, in real time**:

| Filter | What it removes | How |
|---|---|---|
| **Voice only (AI)** | The background hiss, almost completely | A neural network trained to keep speech (DeepFilterNet3), running inside the app with automatic level make-up. Hiss down more than 20 dB with the voice kept. |
| **Clear voice** | Hiss between and under the words, while keeping music | MMSE log-spectral-amplitude estimation with minimum-statistics noise tracking, the classic method of professional radio software. |
| **Whistle & buzz killer** | Heterodyne whistles and the 60/120 Hz buzz of power supplies, with its harmonics | Finds tones that never change and cuts them 30 dB, with 23 Hz precision so music between the buzz harmonics stays. |
| **Noise blanker** | Clicks and crackle from computers, USB cables, LED drivers, dimmers and chargers | Blanks microsecond spikes in the raw radio signal before they can turn into clicks. |
| **Interference map** | Fixed carriers from nearby electronics that look like stations | Learns carriers that carry no programme where nothing is scheduled, remembers them, and the scanner skips them. |
| **Synchronous AM** | Fading distortion, and a whistle or neighbour station on one side of the signal | Locks onto the station's carrier and, when one sideband has interference, listens to the other, cleaner one. |
| **Smooth switching** | The burst of noise when changing station | A short settle time and a soft fade-in on every change. |

### 📟 DATA: decoded on screen
- **Weather fax:** weather maps drawn line by line, lined up automatically, saved as pictures.
- **RTTY** weather text and **NAVTEX** ship warnings, with error correction.
- **🕒 Time stations** and **🕵 spy and mystery stations** (number stations, The Buzzer, The Squeaky Wheel…) to listen to.
- **FIND** tunes to the station coming in best right now; ▶▶ goes to the next one.

---

## 🔌 Hardware
- **Airband Receiver:** see [Compatible receivers](#-compatible-receivers).
- **Shortwave Receiver:** an RTL-SDR dongle with an R820T/R820T2 tuner and a long wire antenna.

## 📬 Stay in the loop
New versions, fixes and new RAQIA radio apps go out by email first. Social media may not show you every post; email always arrives.

[![Get new versions by email](docs/images/email-updates-signup.png)](https://raqiasdr.com/updates?from=github)

## 💬 Help
Found a problem or have a question? Use the **[support form](https://raqiasdr.com/support)**: you can attach a recording or screenshot, and it stays private. New versions by email: **[sign up here](https://raqiasdr.com/updates?from=github)**.

Into ham radio, RF, SDR or aviation? **[Let's connect on LinkedIn](https://www.linkedin.com/in/jeypnet/)**. I share new radio apps, RF projects and what I learn along the way.

## ♥ Support
If you enjoy the apps, you can support them on **[Ko-fi](https://ko-fi.com/kg5zzb)**.

## 📄 License
The source code is not public. See [LICENSE.txt](LICENSE.txt) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the open-source components they include.


<div align="center">

<img src="assets/hero-drive.png" alt="Cannarocks Launcher while driving: the Seal U on the road, with the lane lines shown when ICC is on" width="720">

# Cannarocks Launcher

### The dashboard your BYD Seal U deserves.

A native launcher for DiLink 3.0: your car, the map and your music on one clean screen, built to be read at a glance.

[![Latest version](https://img.shields.io/github/v/release/cannarocks/byd-launcher-releases?label=version&color=7BD4D3&labelColor=171717)](https://github.com/cannarocks/byd-launcher-releases/releases/latest)
![Car](https://img.shields.io/badge/BYD-Seal%20U%20DM--i-7BD4D3?labelColor=171717)
![System](https://img.shields.io/badge/DiLink-3.0%20·%20Android%2010-7BD4D3?labelColor=171717)
![Interface](https://img.shields.io/badge/interface-Italian-7BD4D3?labelColor=171717)

[**Download the latest version**](https://github.com/cannarocks/byd-launcher-releases/releases/latest) · [What's new](CHANGELOG.md) · [Install](#install) · [Community](https://github.com/cannarocks/byd-launcher-releases/discussions)

</div>

---

## Why

The car's screen is big, but the stock home splits it into boxes that don't talk to each other. Cannarocks Launcher rethinks it around one question: **what do you need right now, while you drive?**

- **Parked**, you see the car, its doors, windows and battery, and where you're headed.
- **Driving**, you keep speed, speed limit, the road, the next turn and your music. Everything else steps aside.
- **Everyday actions** (temperature, volume, recirculation, defrost, air direction) live in the dock, one tap away, inside and outside the launcher.

## What it does

<table>
<tr>
<td width="50%" valign="top">

### Your car, live
Electric and fuel range, battery, tyre pressure, doors, windows, lights and warning lights, read straight from the car in real time. While driving, the Seal U on the road with the cruise state; with ICC on, the lane lines the car is following.

### Navigation
Search places and addresses, Home and Work in one tap, pick between alternative routes with time, distance and tolls. The next turn, lanes and arrival stay in view; the voice plays on the car's navigation channel, at its own volume.

### One player for radio and music
FM, DAB, Bluetooth, Spotify and other apps: one player, one tap to switch source.

</td>
<td width="50%" valign="top">

### Climate within reach
Temperature per zone, sync, fan, air direction, heated seats, defrost and recirculation, from the dock or the Climate card.

### Trips
Every trip is logged on its own: distance, time, consumption, electric share, where the energy went and the route on a map. A summary when you arrive, the history whenever you want.

### Side camera with the turn signal <sup>experimental</sup>
Turn the indicator on and that side's camera appears, over any app. It only starts above a minimum speed, so it stays out of the way when parking.

### ADAS alerts
ICC on, ICC off, poor lane visibility, vehicle ahead moved off: the same messages as the instrument cluster, on the big screen too.

### Around the car <sup>experimental</sup>
The car ahead when adaptive cruise stops you in traffic, the blind spot glowing on the lanes beside you, the door opening warning and the parking sensors from above: only what the car actually senses, nothing invented.

</td>
</tr>
</table>

<div align="center">
<img src="assets/car.webp" alt="The BYD Seal U DM-i as the launcher shows it when parked" width="560">
</div>

## Done right, where you don't see it

- **Light.** It only redraws what changes and stops when there's nothing to do, so DiLink stays responsive.
- **Stays your Home.** DiLink puts its stock home back every time the car wakes up: Cannarocks Launcher notices and takes its place again on its own.
- **Updates from the car.** Settings → Info → Updates (*Impostazioni → Info → Aggiornamenti*). Nothing downloads until you tap (the car's data plan is small), and before installing the launcher checks that the file is intact and signed by the author. Want to try what's coming first? Turn on Receive beta versions (*Ricevi versioni beta*) on the same page.
- **No account.** The launcher collects no data for itself. It only connects to the services it uses: the maps, Mapbox for search and routes (which receives your position to compute them and, under its own terms, anonymous usage data) and GitHub to check for updates.

## Install

**You need:** a BYD Seal U DM-i with DiLink 3.0 (Android 10). Other BYD models with the same system may work, but only the Seal U is tested.

1. Download `cannarocks-<version>.apk` from the [latest release](https://github.com/cannarocks/byd-launcher-releases/releases/latest).
2. Install it on the car (from a USB stick or over ADB debugging).
3. Open **Cannarocks Launcher** from the app list and, in Settings (*Impostazioni*), turn on **Use as Home screen** (*Usa come schermata Home*).
4. For the dock outside the launcher, the cameras and keeping the Home after the car wakes up, the launcher uses the car's ADB debugging: the car asks you to allow it the first time.

From then on, updates arrive straight in the car.

### Cannarocks Nav <sup>preview</sup>
A separate native navigator with a 3D map. It installs on its own (`cannarocks-nav-<version>.apk`, when a release includes it) and updates like the launcher.

## What's next

Ideas on the way, and yours are welcome:

- **English interface**, and more languages after it.
- **A home that knows the moment**: different screens when parked, at a red light, driving and charging.
- **The drive view, put to work**: consumption, trip progress and cruise in the space beside the car.
- **Cannarocks Nav and the launcher together**: the next turn on the home, navigation settings in one place.

[**Suggest a feature**](https://github.com/cannarocks/byd-launcher-releases/issues/new?template=feature_request.yml) · [Vote on the ideas](https://github.com/cannarocks/byd-launcher-releases/issues?q=is%3Aissue+is%3Aopen+label%3A%22feature+request%22+sort%3Areactions-%2B1-desc) · [Report a problem](https://github.com/cannarocks/byd-launcher-releases/issues/new?template=bug_report.yml) · [Ask a question or share your setup](https://github.com/cannarocks/byd-launcher-releases/discussions)

## FAQ

**Is this an official BYD app?**
No. It's an independent project, not affiliated with, endorsed or supported by BYD.

**Can I go back to the stock home?**
Yes: in Settings turn off *Use as Home screen* (*Usa come schermata Home*), or uninstall the app. The launcher doesn't modify the car's system.

**Is the interface in English?**
Not yet: the app is in Italian for now.

**Can I use it while driving?**
It's designed to be read at a glance. Anything that needs your attention, like the keyboard, is meant for when the car is parked. Keep your eyes on the road.

---

<sub>
Independent project, not affiliated with BYD Auto Co., Ltd. "BYD", "Seal U" and "DiLink" are trademarks of their respective owners, mentioned only to state compatibility. Software provided as is, without warranty: you install and use it at your own risk, following the rules of the road.
<br><br>
3D model "2024 BYD Seal U DM-i" by Ddiaz Design (Sketchfab), CC BY-NC-SA 4.0 · Inter typeface, SIL Open Font License 1.1 · Maps Esri, HERE, Garmin, © OpenStreetMap · Navigation and search by Mapbox.
</sub>

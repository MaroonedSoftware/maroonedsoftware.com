---
title: Marooned privacy policy
description: What the Marooned live wallpaper and screen saver sends off your device, and why.
---

{/*
    A copy of docs/PRIVACY.md in the Marooned repository (private), which the app's Settings page
    and its Google Play listing link to at this address. Change it whenever that file changes, and
    never move it: the address is printed in a shipped app.
*/}

# Marooned privacy policy

Effective 17 December 2026.

Marooned is a live wallpaper and screen saver. It has no accounts, no ads and no analytics, and it doesn't sell or share anything about you. This page says exactly what leaves your device and why.

## What leaves your device

Marooned talks to one service, [Open-Meteo](https://open-meteo.com), and only for the weather on the island:

- **Your island's location, for the forecast.** While live weather is on (it's a switch in the app), Marooned asks Open-Meteo for a forecast for the island's latitude and longitude, rounded to about 100 metres. Turn live weather off and it stops.
- **A place name, when you type one.** If you type a city into the app to move the island, that name goes to Open-Meteo's geocoding service once, to find its coordinates.

Open-Meteo receives these requests the way any web server does, including your device's IP address. Its own policy is at [open-meteo.com/en/terms](https://open-meteo.com/en/terms).

Marooned doesn't ask for your device's location. With no city set, it guesses a place from your time zone, on the device.

## What stays on your device

The island's save (the castaway's story so far), your settings (the place, live weather and sound), a cache of recent forecasts and the island's models (built once, to start faster) are kept in the app's own storage. Nothing else on your device is read.

Android's own backup may copy the app's storage to your Google account if you have backup turned on; that's between you and Google, and Marooned doesn't see it. Uninstalling Marooned deletes everything it kept.

## Children

Marooned collects no personal information from anyone, children included.

## Changes

If this policy changes, the new version will be posted here with a new date, and the app's store listing will link to it.

## Contact

Questions about this policy go to [support@maroonedsoftware.com](mailto:support@maroonedsoftware.com).

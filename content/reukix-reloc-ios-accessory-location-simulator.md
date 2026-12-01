---
title: Reukix/Reloc iOS Accessory Location Simulator
kicker: OPEN SOURCE
description: "Reukix/Reloc is a Swift-based iOS accessory-level location simulator supporting iAP2, MFi-v3, and NMEA protocols for developers testing GPS-dependent apps witho"
slug: reukix-reloc-ios-accessory-location-simulator
date: 2026-12-01
author: The Daily Byte
tags: ["ai", "ml", "tutorial"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-01/reukix-reloc-ios-accessory-location-simulator.jpg"
---

# Reukix/Reloc: iOS Accessory-Level Location Simulator

The GitHub trending spotlight this week falls on **Reloc**, a Swift repository with 4.37k stars and 1.19k forks that serves as an iOS accessory-level location simulator. For developers building apps that depend on GPS or external hardware location input, Reloc offers a way to inject simulated location data at the accessory protocol layer—bypassing the need for physical iAP2, MFi-v3, or NMEA hardware. In this article, we’ll break down what the repo does, why accessory-level simulation matters, and how you can start using it today.

## What iAP2 and MFi-v3 Mean for Location Simulation

The **iAP2** (Accessory Protocol 2) framework is Apple’s official way for iOS devices to communicate with certified hardware accessories. Every iPhone or iPad interaction with a dock, sensor, or GPS module goes through this layer. The **MFi-v3** (Made for iOS) certification program ensures that accessories comply with Apple’s security and protocol requirements. When an app reads location from a hardware GPS receiver, the data flows through iAP2 → MFi driver → CoreLocation → your app.

Reloc intercepts this chain. Instead of relying on a physical receiver, it injects NMEA-formatted location strings at the iAP2 session level. This means your app believes it’s receiving live GPS data from a certified accessory, even though the coordinates are entirely synthetic. For development and QA teams, this eliminates the friction of carrying development kits through every testing cycle.

## NMEA Sentences: The Language of GPS Data

At the heart of Reloc’s functionality are **NMEA (National Marine Electronics Association) sentences**. These are text-based data formats that GPS receivers broadcast at regular intervals. The most common sentence you’ve likely seen is:

```
$GPRMC,092751.000,A,3059.1935,S,09749.2812,W,0.12,309.33,250524,0.53,E*70
```

Breaking this down:
- `GPRMC` – Recommended Minimum sentence C
- `092751.000` – UTC timestamp
- `A` – Data valid flag
- `3059.1935,S` – Latitude 30°59.1935′ South
- `09749.2812,W` – Longitude 97°49.2812′ West
- `0.12` – Speed over ground (knots)
- `309.33` – Track angle degrees
- `250524` – Date (25 May 2024)
- `0.53,E` – Magnetic variation

Reloc generates and injects customizable NMEA sentences, letting you simulate anything from a static office bench to a moving vehicle on a highway. You can modify latitude, longitude, speed, and timestamp parameters through a simple CLI or Swift API.

## Why Simulate at the Accessory Level?

Testing location-dependent functionality usually requires one of three approaches:

1. **Mocking CoreLocation** – Swapping the CLLocationManager delegate with hardcoded values. This works for unit tests but doesn’t exercise the full data pipeline, including any custom iAP2 communication your app performs.

2. **Using a physical accessory** – The gold standard, but expensive and impractical for every developer on a team. Accessories often cost hundreds of dollars and require FCC/CE certification for mass production.

3. **Simulating GPS at the OS level** – Tools like Xcode’s "Location" menu inject simulated coordinates into CoreLocation, but they don’t go through the iAP2/MFi layer. If your app performs accessory-specific validation (e.g., checking hardware serial numbers, cryptographic handshakes, or firmware version), OS-level simulation falls short.

Reloc fills the gap between options 1 and 2. It sits in the iAP2 stack, so your app’s full code path runs—including any accessory authentication, telemetry parsing, or firmware-driven location corrections—without requiring a physical device per developer.

## Getting Reloc Up and Running

The repository is written in **Swift** and targets iOS 15+. Here’s the minimal steps to get a simulated location streaming into your app:

1. **Clone the repo**  
   ```bash
   git clone https://github.com/Reukix/Reloc.git
   cd Reloc
   ```

2. **Open in Xcode** and select the `Reloc.xcworkspace` scheme. The project includes a Swift Package Manager target and an Xcode extension that adds a "Reloc" menu to the editor.

3. **Build and run** on a physical iOS device (sim
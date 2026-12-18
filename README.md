Andarium-GPS

An experimental Andarium fork focused on advanced GPS and location management for Android guests running on iOS.

Andarium-GPS aims to provide flexible, independent location control for virtual Android environments without changing the actual GPS location of the host iPhone.

Overview

Andarium-GPS is an experimental project based on Kernarium.

The primary goal is to introduce configurable GPS location sources for Android guests, including real iPhone GPS and manually selected geographic coordinates through an Apple MapKit interface.

Location settings are intended to be configurable independently for each guest and applied before Android boots.

Planned Features

* Apple MapKit Integration: Interactive map for selecting geographic coordinates.
* Location Search: Search for cities, addresses, landmarks, and points of interest.
* Manual GPS: Set a custom latitude and longitude for an Android guest.
* Real GPS Mode: Forward the host iPhone’s actual GPS location to the guest.
* Location Modes: Off, Real GPS, and Manual GPS.
* Per-Guest Profiles: Independent location configuration for each Android guest.
* Pre-Boot Configuration: Configure location before starting the Android guest.
* GNSS Integration: Deliver location data to the Android guest through its GNSS subsystem.
* Host Isolation: Keep the host iPhone’s actual location behavior unchanged when using Manual GPS.
* Automated Builds: Explore reproducible iOS build workflows using GitHub Actions and macOS runners.
* IPA Artifacts: Generate IPA builds for user-side signing and installation.

Location Modes

Mode	Description
Off	Disable location injection.
Real GPS	Use the actual iPhone GPS coordinates.
Manual GPS	Use a manually selected location from Apple Maps.

Architecture

The project builds upon the existing Andarium architecture:

* iOS Host: Provides the user interface and location configuration.
* MapKit: Provides map rendering, location search, and coordinate selection.
* AndariumCore: Manages guest configuration and location session lifecycle.
* Native Runtime: Transfers location data to the Android guest.
* Android GNSS HAL: Receives location updates inside the virtual Android environment.

The intended architecture separates host location services from guest location simulation.

Build & Development

This project contains iOS and Android components and may require:

* macOS
* Xcode and the appropriate Apple SDKs
* Swift toolchain
* CMake
* Android build tools
* Git

### Build an unsigned IPA

1. Open the repository's **Actions** tab.
2. Select **Build unsigned Andarium IPA**.
3. Choose **Run workflow** on the `main` branch.
4. When the run completes, download the `Andarium-GPS-unsigned-IPA` artifact.

The workflow checks out the upstream `andarium-1.3` source, applies the Manual GPS patch from `feature/manual-gps`, downloads and verifies the accepted Android kernel/system/AOT artifacts, builds the iOS runtime frameworks, and packages an unsigned IPA on a macOS runner.

The IPA is intentionally unsigned. You must sign it yourself with a compatible sideloading tool. Installation may require signing support for the app's required entitlements; an unsigned archive is not guaranteed to work with every signer.

### Current implementation

The `feature/manual-gps` branch contains the experimental Manual GPS implementation: per-guest coordinate persistence, Apple MapKit search and map selection, and a GNSS location source that does not request or modify the host iPhone's GPS. It has not yet been validated on a physical iPhone.

Project Status

Experimental / Under Development

This repository is intended for research and development. Planned features are not necessarily implemented or tested yet. Build availability and compatibility may change during development.

Upstream Project

Original project: imxieyi/Kernarium

This project is an independent experimental fork. Original copyright notices, licenses, and attributions must be preserved.

Disclaimer

This project is provided for educational and research purposes. Use it responsibly and comply with applicable laws and the licenses of all included components.

Andarium-GPS is not affiliated with or endorsed by Apple. Apple, iPhone, iOS, and MapKit are trademarks of Apple Inc.
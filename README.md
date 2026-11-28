# Soil Moisture Sensor Companion App

Flutter app that pairs with a low-cost handheld soil moisture sensor, built for farmers and citizen scientists. Published on Google Play and the Apple App Store.

This app accompanies the peer-reviewed paper:
Mane, S., Singh, G., Das, N. N., Kanungo, A., Nagpal, N., Cosh, M., & Dong, Y. (2025).
"Development of low-cost handheld soil moisture sensor for farmers and citizen scientists."
*Frontiers in Environmental Science*, 13. https://doi.org/10.3389/fenvs.2025.1590662

## What it does
- Connects to the handheld sensor and reads raw measurements
- Converts readings to soil moisture using calibrated statistical models
- Lets users record, view and share field measurements

## My role
I designed and built the app end to end, and developed the calibration models that
improved measurement accuracy by 18% against field ground truth.

## Tech
Flutter / Dart · cross-platform (Android, iOS) · [add: Bluetooth / storage / any key packages]

## Run locally
flutter pub get
flutter run

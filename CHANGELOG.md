## 0.0.3

Adds an opt-in low-power sensor for Android (resolves [#12](https://github.com/Rishav1995-roy/true_compass/issues/12)).

* New `AndroidCompassSensor` enum and `CompassOptions.androidSensor`. `fused` (default, unchanged) uses the gyroscope-fused rotation vector. `lowPower` uses `TYPE_GEOMAGNETIC_ROTATION_VECTOR` (accelerometer and magnetometer, no gyroscope): less power, but a noisier heading that follows turns more slowly and is more sensitive to nearby metal and magnets. Falls back to the rotation vector, then to the raw sensors, when the device lacks it.
* iOS and web ignore the option. Default behavior is unchanged.

## 0.0.2

Keeps the full pub.dev static analysis score on Flutter 3.50 and later, which deprecates `package:flutter/material.dart`. No API or behavior changes.

## 0.0.1

Initial release.

* `TrueCompass`: heading stream with magnetic and true north, accuracy and calibration streams, configurable update interval, smoothing and screen-rotation compensation.
* `MagneticDeclination`: World Magnetic Model 2025 (WMM2025) in pure Dart, verified against NOAA's published test values.
* `CompassView`: themeable dial with builders, target marker and shortest-arc animation.
* Android (rotation vector sensor, Kotlin, AGP 8 and 9 compatible, no androidx dependency), iOS (CoreLocation heading, Swift Package Manager and CocoaPods) and web (`DeviceOrientationEvent`, iOS Safari permission flow).

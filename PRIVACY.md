# Privacy Policy — FocusedShrimp

_Last updated: 21 April 2026_

FocusedShrimp is a macOS menubar app that watches your posture through
your Mac's built-in camera and reminds you to take breaks from sitting.
This page explains what the app does with your data.

## Short version

- The app processes camera frames **only on your Mac**. Nothing is sent
  to any server, ever.
- The app has **no network access**. It runs inside the macOS App
  Sandbox with camera permission as its only entitlement.
- **No accounts, no sign-up, no analytics, no tracking.**
- The developer collects **no data** from this app.

## What FocusedShrimp does with your camera

When the app is running, it reads one frame every ~200 ms from your
Mac's built-in camera and passes it through Apple's on-device Vision
framework. Vision returns body pose keypoints and a face rectangle —
never the raw image — which the app uses to classify each moment as
sitting, standing, or away from the desk. The keypoints are kept in
memory only. The raw camera frames are not saved anywhere.

The camera indicator light on your Mac stays on whenever the app is
running, because pose detection is a real-time local computation. You
can pause detection at any time from the menubar popover, which stops
the camera.

## What FocusedShrimp saves on your Mac

The app writes a single file to
`~/Library/Application Support/FocusedShrimp/timeline.csv`. This file
contains a compact, human-readable log of your posture states over
time (sitting / standing / away, with timestamps). It is what lets the
**Today** and **Week** views survive a restart.

This file never leaves your Mac. You can delete it at any time; the
app will start a fresh log on the next launch.

## What the developer receives

Nothing. The app does not phone home, does not send crash reports,
does not send analytics, and does not open any network connection.
The developer has no way of knowing that you installed, used, or
stopped using FocusedShrimp.

## Third parties

None. The app uses only Apple's system frameworks (AVFoundation,
Vision, SwiftUI, AppKit). There are no third-party SDKs embedded.

## Changes to this policy

If anything above ever changes, it will be updated in this file and
reflected in the next version of the app. The source of truth lives
here on GitHub, so you can see exactly when and how the policy
evolves.

## Contact

If you have questions about your privacy while using FocusedShrimp,
open an issue at
[github.com/sudilkovsky/focused-shrimp-legal](https://github.com/sudilkovsky/focused-shrimp-legal/issues).

The app source is open at
[github.com/sudilkovsky/focused-shrimp](https://github.com/sudilkovsky/focused-shrimp).

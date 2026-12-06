# X-Shock

Historical Android Xposed module for customizing media-control behavior in the G-SHOCK+ companion app.

## Features

- Suppresses the original location-enable prompt.
- Shows the Android volume overlay when volume is adjusted.
- Extends play/pause behavior to other media apps on compatible rooted devices.

## Implementation

Java, Android SDK, Xposed API 82. The original project targets API 26 (minimum API 16). Hook definitions are separated from utility and module code.

## Status and requirements

Legacy experiment. Requires a compatible Xposed environment and the historical companion-app version. Modern Android, LSPosed and current Casio app compatibility have not been verified. No current build or release is claimed.

Independent project; not affiliated with Casio or G-SHOCK.

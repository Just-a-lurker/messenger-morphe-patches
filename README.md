# Messenger Morphe Patches

Ad-removal, QuickSnap removal, and coexist patches for Messenger on Android, built for [Morphe](https://morphe.software).

## Patches

Every patch is enabled by default and has no runtime settings. They target Messenger `589.0.0.118.98`.

- **Remove QuickSnap**: Removes Messenger's Locket-style ephemeral photo sharing (QuickSnap / Instants / S'more) from the inbox tray, corner peek, toolbar, jewels, widgets, activities, and push notifications.
- **Hide inbox and thread promotions**: Hides quick-promotion banners in Messenger's thread list and thread view, growth promotion units, Active Now and storage upsell banners, ad creation prompts, and Marketplace promos.
- **Hide business and marketing ads**: Disables Messenger marketing messages, business marketing messaging, Click-to-Messenger ad context banners, and professional-mode ad creation entry points.
- **Block ad telemetry**: Stops Limit Ad Tracking reports, advertiser-ID GraphQL uploads, Privacy Sandbox attribution pings, and ad impression lifecycle tracking.
- **Disable Audience Network**: Disables Audience Network activity components in Messenger's manifest.
- **Install beside Meta's apps**: Renames Meta's shared `FB_APP_COMMUNICATION` and `receiver.permission.ACCESS` permissions under `app.justalurker.` (matching `facebook-morphe-patches`) so patched Messenger and stock Meta apps can coexist cleanly.

## Usage

Use the standalone Messenger `589.0.0.118.98` APK (`arm64-v8a`, `nodpi`).

1. Install [Morphe](https://morphe.software).
2. Add this repo's patch bundle URL in Morphe, or pick the `.mpp` from [Releases](https://github.com/Just-a-lurker/messenger-morphe-patches/releases).
3. Select the Messenger APK and apply the patches.

## Supported patches

<!-- PATCHES_START EXPANDED -->
| Supported version |
| :---: |
| 589.0.0.118.98 |
<!-- PATCHES_END -->

## License

GPL-3.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

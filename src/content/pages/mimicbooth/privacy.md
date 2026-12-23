---
title: 'MimicBooth Privacy Policy'
seo:
  title: 'MimicBooth Privacy Policy'
  description: 'Plain-language privacy policy for MimicBooth: offline-first on-device photo booth with no accounts, no tracking, and no developer-collected data.'
---

**Last updated:** December 23, 2026  
**Developer:** Alexandre Rimthong  
**Contact:** [rimthong@gmail.com](mailto:rimthong@gmail.com)

## The short version

- **Offline-first by design:** Taking photos, rendering strips and animated GIFs, and applying AI virtual backgrounds all happen locally on your iPad or iPhone.
- **No data collected by the developer:** MimicBooth has no user accounts, no developer-operated servers, no third-party SDKs, no analytics, no advertising, and no tracking. I never receive your photos, email addresses, phone numbers, or usage data.
- **On-device AI:** Virtual background cutouts use Apple's on-device Vision framework (`VNGeneratePersonSegmentationRequest`) and local chroma-key processing. No photos are sent to any external AI service.
- **Local printing:** Optional printing uses Apple AirPrint over your local Wi-Fi network and never contacts any external server.
- **Optional self-hosted sharing:** If you choose to pair your own self-hosted sharing relay, media is sent only to the HTTPS server URL that you configure and control.

---

## 1. Data stored on your device

All event configurations, captured photos, composed strips, thumbnails, and animated GIFs are stored locally inside MimicBooth's app-private storage on your device until you delete the event or uninstall the app.

- **Preferences:** The app uses iOS `UserDefaults` strictly for local app state (such as the currently selected event and your chosen default AirPrint printer).
- **Security credentials:** Your Host PIN is stored only as a salted SHA-256 hash in the iOS Keychain. If you pair a self-hosted relay, its device bearer token is also stored in the iOS Keychain. Neither is written to logs or exported event bundles.
- **Photos library:** Saving a strip or GIF to Apple Photos is always explicit and uses iOS's **Add Photos Only** permission. Selecting event logos, custom footers, or background images uses the system photo picker, which does not grant the app read access to your library.

---

## 2. Permissions requested

- **Camera:** Used to show the live booth preview and capture photos for your strips and animated GIFs.
- **Photos (Add Only):** Used only when you tap **Save to Photos** in Host Gallery to copy a composed strip or GIF into your Photos library.

If you decline a permission, MimicBooth continues to handle it gracefully and provides a link to iOS Settings if you decide to enable it later.

---

## 3. Local network printing (optional)

Printing is optional and uses Apple's standard AirPrint system (`UIPrintInteractionController` and `UIPrinterPickerController`) to send rendered 4×6" sheets directly to a printer on your local network (such as a Canon SELPHY CP1500). Print sheets are rendered in memory and never sent to any developer server.

---

## 4. Self-hosted sharing relay (optional)

MimicBooth works completely offline without any server. If an event host chooses to enable digital sharing (expiring QR download links, Email, SMS, Slack, or Discord), the host explicitly enters their own self-hosted relay URL and device token in **Host Mode → Relay**.

When a self-hosted relay is configured and a guest chooses to share:

- The composed strip (and animated GIF, if enabled) and the guest's requested destination (such as an email address, phone number, or configured chat channel) are sent over HTTPS solely to the server URL controlled by the event host.
- If the network is temporarily unavailable, the pending share request stays in a local delivery queue on the device until it delivers or the host cancels or deletes the event.
- The event host (not the MimicBooth developer) operates that relay and controls its retention period and third-party messaging accounts (such as Resend, Twilio, Slack, or Discord).

If no relay is configured, MimicBooth makes no internet network requests at all.

---

## 5. Deleting your data

- **On the device:** Delete any event in **Host Mode → Events** to remove its saved photos, strips, GIFs, and share queue from the device, or uninstall MimicBooth to remove all local app data.
- **At a self-hosted relay:** If you attended an event where the host enabled their own sharing relay, ask the event host to delete the event from their relay.

---

## 6. Changes and contact

If MimicBooth's data practices ever change (for example, if an optional hosted sharing service is introduced in a future version), this privacy policy and the App Store privacy nutrition label will be updated before that feature ships.

Questions or privacy requests? Email **[rimthong@gmail.com](mailto:rimthong@gmail.com)** or visit the **[MimicBooth Support page](/mimicbooth/support/)**.

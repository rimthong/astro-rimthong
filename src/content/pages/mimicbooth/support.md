---
title: 'MimicBooth Support'
seo:
  title: 'MimicBooth Support'
  description: 'Setup guide, camera and AirPrint Canon CP1500 troubleshooting, self-hosted relay notes, and contact details for MimicBooth.'
---

Need help setting up **MimicBooth** for a party or event? Here are quick answers to the most common setup questions, or email me directly at **[rimthong@gmail.com](mailto:rimthong@gmail.com)**.

- **Overview:** [MimicBooth project page](/projects/mimicbooth)
- **Privacy:** [MimicBooth Privacy Policy](/mimicbooth/privacy/)
- **Direct contact:** [rimthong@gmail.com](mailto:rimthong@gmail.com) or [contact page](/contact)

---

## Getting Started

1. **Create an event:** Open the **Events** tab, tap **New Event**, pick your layout (`Single Photo`, `3-Shot Strip`, or `4-Shot Grid`), set your countdown timers, and customize colors, logo, or a custom strip footer image.
2. **Set a Host PIN:** On the **Booth** tab, tap **Start Guest Mode**. The first time you launch Guest Mode, MimicBooth will ask you to set a 4 to 6 digit Host PIN.
3. **Exiting Guest Mode:** Press and hold the subtle **lock icon** in the top-left corner of Guest Mode for **1.5 seconds**, then enter your Host PIN.
4. **Locking the iPad for a party:** Open the **Guided Access** tab in Host Mode for step-by-step instructions on enabling iPadOS Guided Access so guests stay inside the booth app.

---

## Camera & Photos Permissions

- **Camera access declined:** If you tapped "Don't Allow" when MimicBooth requested camera access, tap **Open Settings** on the recovery screen (or open **Settings → Privacy & Security → Camera** and turn on **MimicBooth**), then return to the app and tap **Try Again**.
- **Saving strips to Apple Photos:** MimicBooth only asks for **Add Photos Only** access when you tap **Save to Photos** in **Host Mode → Gallery**. If it was declined, tap **Open Settings** below the status message (or open **Settings → MimicBooth → Photos**) and select **Add Photos Only**.
- **AI virtual backgrounds:** Apple Vision Person Cutout runs 100% on-device with no internet connection required. Upload your own background images in **Events → Edit Event → Backgrounds & Greenscreen**.

---

## Printing & Canon SELPHY CP1500 Tips

MimicBooth works completely offline without a printer. If you want physical 4×6" prints at your event:

- **AirPrint connection:** Make sure your iPad (or iPhone) and your AirPrint printer are on the same local Wi-Fi network. On a **Canon SELPHY CP1500**, you can also use the printer's Direct Wi-Fi mode if venue Wi-Fi blocks local device discovery.
- **1-tap direct printing:** Pair your printer once on the **Booth** tab (**Choose Printer**) so guests do not have to navigate the iOS AirPrint sheet on every session. Use **Print 4×6 Test Sheet** before guests arrive to check paper alignment.
- **Two different strips per 4×6" sheet:** Enable **Allow guests to pair 2 different strips** in your event settings (on by default) so guests can take up to 4 sets in one turn and pair any two onto a single 4×6" sheet.
- **Venue Wi-Fi hiccups:** If printing fails mid-party, every raw photo and strip is still saved locally on the device. You can reprint single sessions or pair any two past sessions later from **Host Mode → Gallery → Pair Strips**, and even swap filters or apply AI virtual backgrounds retroactively.

---

## Optional Self-Hosted Sharing Relay

MimicBooth requires no account and no server to capture, compose, save, and print photos.

If you want guests to share strips by **QR code, Email, SMS, Slack, or Discord**, MimicBooth supports pairing with your own self-hosted relay (the reference deployment runs on **Cloudflare Workers + private R2 + D1**). Configure your relay's HTTPS URL and bearer device token in **Host Mode → Relay**. Without a configured relay, sharing stays disabled and the app stays completely offline.

---

## Contact & Bug Reports

Running into an issue or have a feature request? Email **[rimthong@gmail.com](mailto:rimthong@gmail.com)** with your device model (iPad/iPhone), iOS version, and what happened. I read every note and reply as quickly as I can.

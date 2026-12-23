---
title: 'MimicBooth: Offline-First iPad Photo Booth'
featureImage:
  src: '/mimicbooth-showcase.jpg'
  alt: 'Three MimicBooth iPad screenshots side by side showing the Guest Mode attract screen with live preview and sample strip, the Review screen with Roulette virtual backgrounds, and the Dual 2x6 print preview sheet'
  caption: 'MimicBooth running on iPad: Guest Mode attract screen with live crop guide and sample strip, Review screen with Roulette AI virtual backgrounds, and 4×6" dual-strip print pairing.'
seo:
  title: 'MimicBooth: Offline-First iPad Photo Booth'
  description: 'An offline-first iPad photo booth with AI virtual backgrounds, animated GIFs, Canon CP1500 dual-strip printing, custom footers, and optional Cloudflare sharing.'
  image:
    src: '/mimicbooth-showcase.jpg'
---

**MimicBooth** is an offline-first iPad (and iPhone) photo booth built for real parties and work events, without recurring per-event subscriptions, mandatory cloud accounts, or fragile venue Wi-Fi dependencies.

It saves branded photo strips and animated GIF loops directly to local app-private storage, works with AirPrint dye-sublimation printers like the **Canon SELPHY CP1500**, and optionally connects to a self-hosted **Cloudflare Workers + R2 + D1** relay for QR, Email, SMS, Slack, and Discord sharing.

- **Availability:** Currently in **TestFlight** beta, preparing for a free App Store v1.0 release and **open-source** codebase (bring your own Cloudflare hosting), with an optional paid hosted tier under consideration for anyone who wants a no-fuss setup.
- **Want to test it for a holiday party?** **[Reach out on the contact page](/contact)** for a TestFlight invite.
- **Docs & App Store Info:** **[Support](/mimicbooth/support/)** · **[Privacy Policy](/mimicbooth/privacy/)**
- **Engineering Story:** **[Building MimicBooth with Coding Agents (From a Beach in Saint Martin to a Holiday Party)](/blog/building-mimicbooth-with-coding-agents)**

---

## Key Features

- **Offline-first & durable by default:** Capturing, composing strips and GIFs, and resetting for the next guest all work with zero internet access. Raw originals and composed strips are flushed to disk before acknowledging completion, so even if venue Wi-Fi or printing fails mid-party, every photo stays safe in Host Gallery for post-event printing and export.
- **Three templates + animated GIF loops:** Single Photo (`1_shot`), classic 3-Shot Strip (`3_strip`), and 4-Shot Grid (`4_grid`), plus optional looping animated GIFs rendered on-device from the same shots.
- **Virtual backgrounds & Roulette:** Supports both **Apple Vision on-device AI Person Cutout** (no physical backdrop needed) and **Greenscreen chroma-key**, with a **Roulette** mode that puts a different uploaded background behind each shot in a strip.
- **Smart Dual 2×6" CP1500 printing:** Standard 4×6" dye-sub printers normally print two identical 2×6" strips per sheet. MimicBooth lets guests capture up to 4 sets in a visit and pair any two sets side-by-side onto one 4×6" sheet (with calibrated CP1500 outer margins, center cut ticks, and bottom tear-line safe area), alongside 4×6" Postcard Collage and 4×6" Full Photo layouts.
- **Customizable per-format strip footers:** Use generated Title, Subtitle, and Logo branding, or upload custom PNG (preserving transparency) and JPEG footer artwork with **Fit (No Crop)** or **Fill (Edge-to-Edge)** sizing, plus optional per-print-format overrides (`Digital`, `Dual 2×6"`, `4×6" Collage`, `4×6" Full Photo`) and a live multi-format preview in the Event Editor.
- **Host Gallery with retroactive editing:** Protected behind a salted Host PIN (`Keychain`) and designed to pair with iPadOS Guided Access. Hosts can inspect every session, pair any two past sessions onto a 4×6" sheet, change photo filters or retroactively apply AI virtual backgrounds to previously taken shots, and export the full event.
- **Optional owner-controlled digital sharing:** Pair the iPad with a lightweight **Cloudflare Workers + private R2 + D1** relay to enable expiring QR download links, Email (Resend), SMS (Twilio), one-tap **Post to Slack**, and Discord sharing, while keeping all provider API keys strictly on the relay and out of event exports.

---

## Inside the App

<div class="my-8 grid grid-cols-1 sm:grid-cols-2 gap-6">
  <figure class="m-0">
    <button
      type="button"
      class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
      aria-label="Enlarge MimicBooth Guest Mode attract screen screenshot"
      aria-haspopup="dialog"
      data-lightbox-src="/mimicbooth-attract.jpg"
      data-lightbox-alt="MimicBooth Guest Mode attract screen with live camera preview, sample 3-frame strip, virtual background picker, and Tap to Start button"
      data-lightbox-caption="Guest Mode attract screen: live 4:3 crop guide, sample strip preview with custom event footer, background selector pills, and one-tap start."
    >
      <img src="/mimicbooth-attract.jpg" alt="MimicBooth Guest Mode attract screen with live camera preview, sample 3-frame strip, virtual background picker, and Tap to Start button" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
      <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge</span>
    </button>
    <figcaption class="mt-1 text-xs text-slate-500">Guest Mode attract screen with sample strip and background pills.</figcaption>
  </figure>
  <figure class="m-0">
    <button
      type="button"
      class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
      aria-label="Enlarge MimicBooth Review screen with Roulette virtual backgrounds"
      aria-haspopup="dialog"
      data-lightbox-src="/mimicbooth-review-roulette.jpg"
      data-lightbox-alt="MimicBooth Review screen showing a 3-shot strip with three different festive virtual backgrounds, filter pills, and Take Another Set button"
      data-lightbox-caption="Guest Review screen: toggle between Photo strip and Animated loop, switch filters or Roulette virtual backgrounds, or take up to 4 sets to pair for printing."
    >
      <img src="/mimicbooth-review-roulette.jpg" alt="MimicBooth Review screen showing a 3-shot strip with three different festive virtual backgrounds, filter pills, and Take Another Set button" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
      <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge</span>
    </button>
    <figcaption class="mt-1 text-xs text-slate-500">Guest Review screen with Roulette backgrounds and multi-set capture.</figcaption>
  </figure>
  <figure class="m-0">
    <button
      type="button"
      class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
      aria-label="Enlarge MimicBooth Dual 2x6 print preview sheet"
      aria-haspopup="dialog"
      data-lightbox-src="/mimicbooth-dual-strip-preview.jpg"
      data-lightbox-alt="MimicBooth Print Format and Preview modal showing Set 1 and Set 2 paired side-by-side on a 4x6 dual photo strip sheet"
      data-lightbox-caption="Dual-strip print pairing: combine two different sets on one 4×6 inch CP1500 sheet so guests walk away with two distinct 2×6 inch strips."
    >
      <img src="/mimicbooth-dual-strip-preview.jpg" alt="MimicBooth Print Format and Preview modal showing Set 1 and Set 2 paired side-by-side on a 4x6 dual photo strip sheet" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
      <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge</span>
    </button>
    <figcaption class="mt-1 text-xs text-slate-500">Pairing Set 1 and Set 2 onto one 4×6" dual-strip print sheet.</figcaption>
  </figure>
  <figure class="m-0">
    <button
      type="button"
      class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
      aria-label="Enlarge MimicBooth instant sharing options screenshot"
      aria-haspopup="dialog"
      data-lightbox-src="/mimicbooth-sharing.jpg"
      data-lightbox-alt="MimicBooth sharing buttons showing Send by Email, Text me the link, Post to Slack confirmation, and Post to Discord"
      data-lightbox-caption="Optional relay-backed sharing: Email, SMS, Slack, and Discord delivery with local outbox retry when offline."
    >
      <img src="/mimicbooth-sharing.jpg" alt="MimicBooth sharing buttons showing Send by Email, Text me the link, Post to Slack confirmation, and Post to Discord" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
      <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge</span>
    </button>
    <figcaption class="mt-1 text-xs text-slate-500">One-tap Email, SMS, Slack, and Discord sharing backed by a durable outbox.</figcaption>
  </figure>
</div>

---

## Architecture & How It Was Built

MimicBooth separates deterministic logic from hardware and UI across three boundaries:

- **`Packages/MimicBoothCore` (Swift 6 Package):** Domain models, booth session state machine, deterministic CoreGraphics strip/GIF/300-DPI print sheet composers, Vision and chroma-key background compositor, durable atomic `EventStore`, portable event bundles, and delivery outbox logic. Verified in seconds by **174 automated unit and integration tests** with zero SwiftUI or `AVCaptureSession` dependencies.
- **`apps/MimicBoothApp` (SwiftUI + AVFoundation, generated via XcodeGen):** Thin native iPadOS/iOS kiosk shell wrapping `MimicBoothCore`, live camera preview, AirPrint/CP1500 printing, and Host Mode tooling.
- **`services/mimicbooth-relay` (TypeScript on Cloudflare Workers + R2 + D1):** Optional self-hosted delivery relay holding provider secrets and serving expiring download links.

I built MimicBooth as a follow-up to [DiskGoblin](/projects/diskgoblin) to test how far the same coding-agent workflow carries when real cameras, iOS TestFlight signing, dye-sublimation printers, and a company holiday party enter the picture, including wrapping up the final week remotely from a beach in Saint Martin to my Mac mini at home. Read the full story in **[Building MimicBooth with Coding Agents](/blog/building-mimicbooth-with-coding-agents)**.

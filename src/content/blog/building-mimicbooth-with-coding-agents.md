---
title: 'Building MimicBooth with Coding Agents: From a Beach in Saint Martin to a Holiday Party'
excerpt: 'What happened when I took my coding-agent workflow out of a pure-software sandbox and into iOS cameras, Swift 6 TestFlight crashes, Canon CP1500 printers, and a real company holiday party.'
publishDate: 'Dec 20 2026'
isFeatured: true
featureImage:
  src: '/mimicbooth-beach-coding.jpg'
  alt: 'Alexandre Rimthong smiling over a black MacBook Air on a wooden beach picnic table in Saint Martin surrounded by palm trees, sand, a hammock, and beach calisthenics bars'
  caption: 'Cutting a MimicBooth TestFlight release from a wooden picnic table in Saint Martin between workout sets on the beach.'
seo:
  title: 'Building MimicBooth with Coding Agents from the Beach'
  description: 'Building an offline-first iPad photo booth with coding agents, finishing the final sprint from Saint Martin, and seeing where physical testing still matters.'
  image:
    src: '/mimicbooth-beach-coding.jpg'
  pageType: 'article'
---

After **[building DiskGoblin with coding agents](/blog/building-diskgoblin-software-factory)**, I wanted to try a harder test.

DiskGoblin was a clean, predictable software sandbox: a Rust filesystem scanner and a React treemap. No camera hardware, no iOS code signing, no printers, and no party guests tapping an iPad after a couple of drinks.

I also had a real itch to scratch. Every time I looked at iPad photo booth apps for an occasional party or work event, the options felt clunky, missed features I wanted, or cost way too much for something you only pull out a few times a year. I wanted an offline-first iPad photo booth with AI virtual backgrounds, animated GIFs, Canon SELPHY CP1500 printing, and optional self-hosted sharing, ready in time for our company holiday party.

That became **[MimicBooth](/projects/mimicbooth)**. Over six weeks (November 8 to December 20, 2026), I shipped **54 scoped issues (`MB-000` to `MB-054`)**, **73 pull requests**, **50 logged coding-agent runs**, **174 automated core tests**, and **9 TestFlight builds**. I wrapped up the final week remotely from a beach in **Saint Martin** right before our **Dialogue Joyeuses Fêtes 2026** holiday party.

Here is how the remote setup worked, where physical devices and printers broke our assumptions, and why human testing still mattered most.

---

## 1. The Final Week from a Beach in Saint Martin

To be clear, I sadly did not spend six weeks on vacation. I was in **Saint Martin** for the last week before the party, and I still wanted to get the app across the finish line without fighting Xcode over beach Wi-Fi.

My **Mac mini** stayed plugged in at home running **herdr**, and I connected to it from my phone on the beach using **heelr** over **Tailscale**. Whenever I needed to cut a signed TestFlight build or inspect an archive, I opened my **MacBook Air** at a picnic table. The rest of the time, I reviewed specs, triaged issues, and dispatched agent runs from my phone between sets on the beach workout bars.

<figure class="my-8">
  <video
    class="w-full h-auto rounded-2xl shadow-md"
    autoplay
    loop
    muted
    playsinline
    controls
    poster="/mimicbooth-beach-coding.jpg"
  >
    <source src="/mimicbooth-beach-timelapse.mp4" type="video/mp4" />
  </video>
  <figcaption class="mt-2 text-center text-xs sm:text-sm text-slate-500">
    The async loop in Saint Martin: dispatch a scoped issue to the Mac mini at home via heelr over Tailscale, do a set on the beach bars, walk back to review the PR.
  </figcaption>
</figure>

The setup only worked smoothly because I kept the same split of roles I used on DiskGoblin:

- **Architect & Orchestrator (me + Antigravity):** Wrote `docs/architecture.md`, six Architecture Decision Records (`ADR-001` through `ADR-006`), `AGENTS.md`, and bounded issue specs (`docs/backlog/MB-XXX-*.md`), then reviewed diffs and handled merges.
- **Coding Agents (dispatched into isolated Git worktrees `.worktrees/MB-XXX` on the Mac mini):**
  - **Codex CLI (`openai/gpt-6.1-sol`):** 31 logged runs (SwiftUI and AVFoundation wiring, Swift 6 concurrency fixes, CoreGraphics composition, storage and portability, and larger UI features).
  - **OpenCode (`openrouter/deepseek/deepseek-v4.1-flash-1017`):** 19 logged runs (bounded domain modules, validators, outbox logic, relay endpoints, and release docs).

<div class="my-8 grid grid-cols-1 sm:grid-cols-2 gap-6 items-start">
  <figure class="m-0">
    <button
      type="button"
      class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
      aria-label="Enlarge Saint Martin beach lounger photo"
      aria-haspopup="dialog"
      data-lightbox-src="/mimicbooth-beach-lounger.jpg"
      data-lightbox-alt="Feet up on a beach lounger in Saint Martin looking past a small palm tree toward boats on turquoise water"
      data-lightbox-caption="Waiting on xcodebuild and 174 Swift tests running on the Mac mini back home."
    >
      <img src="/mimicbooth-beach-lounger.jpg" alt="Feet up on a beach lounger in Saint Martin looking past a small palm tree toward boats on turquoise water" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
      <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge</span>
    </button>
    <figcaption class="mt-1 text-xs text-slate-500">Waiting for the Mac mini back home to finish <code>verify-ios-sim.sh</code>.</figcaption>
  </figure>
  <figure class="m-0">
    <button
      type="button"
      class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
      aria-label="Enlarge Saint Martin beach tortoise photo"
      aria-haspopup="dialog"
      data-lightbox-src="/mimicbooth-beach-tortoise.jpg"
      data-lightbox-alt="A close-up of a red-footed tortoise with yellow-spotted legs on beach sand in front of a thatched palapa in Saint Martin"
      data-lightbox-caption="Occasional local code reviewer in Saint Martin. Strong opinions on build times."
    >
      <img src="/mimicbooth-beach-tortoise.jpg" alt="A close-up of a red-footed tortoise with yellow-spotted legs on beach sand in front of a thatched palapa in Saint Martin" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
      <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge</span>
    </button>
    <figcaption class="mt-1 text-xs text-slate-500">Local code reviewer checking in on the pacing of the build.</figcaption>
  </figure>
</div>

---

## 2. Architecture That Holds Up Remotely

Mobile apps are trickier for coding agents than CLI tools because you cannot unit-test an `AVCaptureSession` or an AirPrint sheet in headless CI. To keep feedback fast, I split the codebase so most of the logic could be tested deterministically in a few seconds:

1. **Pure Swift 6 Core (`Packages/MimicBoothCore`):** Domain models, the booth session state machine, EXIF orientation math, CoreGraphics strip/GIF/300-DPI print composers, Vision and chroma-key background replacement, atomic `EventStore` storage, portable event bundles, and the delivery outbox. It cannot import `SwiftUI` or `AVCaptureSession`, and every PR has to pass `swift test --package-path Packages/MimicBoothCore` (**174 unit and integration tests**).
2. **Thin Native Shell (`apps/MimicBoothApp`):** Generated via XcodeGen from `project.yml` so agents never hand-edit `.xcodeproj` XML. Every UI PR ran `./scripts/verify-ios-sim.sh` and `./scripts/archive-testflight.sh --verify-only`.
3. **Offline-First & Relay-Held Secrets (`ADR-003`, `ADR-004`):** Capture, composition, and local saves work 100% offline. Optional digital sharing (expiring QR links, Email via Resend, SMS via Twilio, Slack, and Discord) goes through a small **Cloudflare Workers + private R2 + D1** relay (`services/mimicbooth-relay`) so provider API keys stay off the iPad and out of exported event files.

```bash
# Local gates required inside every isolated worktree
swift test --package-path Packages/MimicBoothCore
./scripts/verify-ios-sim.sh
./scripts/archive-testflight.sh --verify-only --overwrite
```

Across **50 logged runs**, **48 were accepted on the first PR (96%)**, with a median active execution time of **5.2 minutes** per issue.

Then I actually installed the app on my phone, my iPad, and a Canon printer, and found all the things tests do not see.

---

## 3. Four Things Only Physical Testing Caught

My initial backlog (`MB-000`) had 17 issues. By the end, MimicBooth hit **54 issues**. Almost all of those extra 37 issues came from holding the iPad, using the app like a guest, and running it at a real party.

### 1. The Release-Only Swift 6 Crash (`MB-043`)
Build `0.1.0 (1)` passed all unit tests, built cleanly for Simulator, and archived without errors. As soon as I opened it from TestFlight on my iPhone, it crashed on launch.

I pulled the `.ips` crash log off my phone and handed it to the orchestrator. Thread 12 (`com.apple.SwiftUI.AsyncRenderer`) had hit a `SIGTRAP` inside `_dispatch_assert_queue_fail`, called from `-[UIDynamicProviderColor _resolvedColorWithTraitCollection:]`. The problem was `@MainActor` on `enum BrandTokens`. Under Swift 6, that inserted a MainActor executor check inside the dynamic `UIColor` provider closure, and SwiftUI resolves dynamic colors off the main thread in Release builds.

Removing `@MainActor` from `BrandTokens` and marking `adaptive(light:dark:)` `nonisolated` fixed it. We checked the Release dSYM disassembly to confirm no MainActor checks remained before cutting Build 2. Simulator never caught it.

### 2. UX Gaps You Only Notice by Using the App (`MB-044` to `MB-051`)
Once I started tapping around on the iPad, several practical issues stood out right away:
- **Tall-strip hit-testing bug (`MB-044`):** In Host Gallery, tapping a 3-shot strip with an animated GIF only worked if you tapped the date text, not the image itself. SwiftUI's `.scaledToFill()` thumbnail was overflowing its layout bounds and messing up hit testing. Putting the image in a fixed `.overlay` with `.allowsHitTesting(false)` and an explicit `.contentShape(...)` fixed it.
- **Avoiding identical 2×6" strips on a Canon CP1500 (`MB-045` to `MB-046`):** Dye-sub 4×6" printers normally print two identical 2×6" strips side-by-side that you cut apart. That felt like a missed opportunity, so we added multi-set visits: guests can take up to 4 sets in a turn and pick any two sets to pair on one 4×6" sheet (or you can pair any two past sessions later in Host Gallery).
- **Custom footers across different aspect ratios (`MB-048` to `MB-051`):** Uploading a custom PNG or JPEG banner to replace the generated title and logo worked nicely until I tested a `600×420` (1.4:1) banner made for Dual 2×6" printing and saw the top get cropped off on the wider `900×395` (2.3:1) digital strip. That led to optional **per-print-format footer overrides** (`Digital`, `Dual 2×6"`, `4×6" Collage`, `4×6" Full Photo`) and a multi-format Live Preview switcher in the Event Editor.

<figure class="my-8">
  <button
    type="button"
    class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
    aria-label="Enlarge MimicBooth iPad app three-screen showcase"
    aria-haspopup="dialog"
    data-lightbox-src="/mimicbooth-showcase.jpg"
    data-lightbox-alt="Three MimicBooth iPad screenshots showing the Guest Mode attract screen, the Roulette virtual backgrounds Review screen, and the Dual 2x6 print preview modal"
    data-lightbox-caption="MimicBooth on iPad: Guest Mode attract screen, Roulette AI virtual backgrounds on Review, and Dual 2×6 inch print pairing with a custom Joyeuses Fêtes 2026 footer."
  >
    <img src="/mimicbooth-showcase.jpg" alt="MimicBooth iPad showcase showing Attract, Roulette Review, and Dual 2x6 Print Preview screens" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
    <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge screenshot</span>
  </button>
  <figcaption class="mt-2 text-center text-xs sm:text-sm text-slate-500">
    Left to right: Guest Mode attract screen, Review screen with Roulette AI virtual backgrounds, and pairing Set 1 + Set 2 onto one 4×6" print sheet.
  </figcaption>
</figure>

### 3. Party Night, Venue Wi-Fi, and Post to Slack (`MB-052` to `MB-053`)
We brought the iPad to our **Dialogue holiday party**, and people had a blast with it. They loved the countdown, the animated loops, and the Roulette virtual backgrounds. The biggest hit for a work party was **one-tap Post to Slack**. I have not really seen that in other photo booth apps, and having strips drop straight into the company party channel made it way more fun for everyone in the room.

On the flip side, the **printer would not connect properly on the venue network** that night.

Because MimicBooth saves everything locally first (`ADR-003`), it still saved the day. Every raw photo and rendered strip stayed on the iPad, so I can print strips on request afterward. When I tried printing paired strips at home on my Canon CP1500 from **Host Gallery → Pair Strips**, I noticed another miss: `SessionRecord` had not saved which virtual background each guest picked, and Pair Strips did not have background controls.

Two issues later (`MB-052` and `MB-053`), sessions persist their filter and background settings, and Host Gallery lets you change filters or **retroactively add Apple Vision AI Person Cutout and virtual backgrounds** to older photos right inside Pair Strips and Session Detail.

<figure class="my-8 max-w-sm mx-auto">
  <button
    type="button"
    class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
    aria-label="Enlarge MimicBooth Post to Slack sharing screenshot"
    aria-haspopup="dialog"
    data-lightbox-src="/mimicbooth-sharing.jpg"
    data-lightbox-alt="MimicBooth Guest Mode sharing screen showing Send by Email, Text me the link, Post to Slack confirmation message, and Post to Discord"
    data-lightbox-caption="One-tap Post to Slack was a big hit at the company holiday party. Strips post straight to the event channel while bot tokens stay on the Cloudflare relay."
  >
    <img src="/mimicbooth-sharing.jpg" alt="MimicBooth Guest Mode sharing screen with Post to Slack confirmation" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
    <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge screenshot</span>
  </button>
  <figcaption class="mt-2 text-center text-xs sm:text-sm text-slate-500">
    One-tap <strong>Post to Slack</strong> turned out to be a big hit for a work party.
  </figcaption>
</figure>

### 4. Fixing Print Alignment from a Phone Photo (`MB-054`)
Once I printed a real paired sheet on the Canon SELPHY CP1500 at home, I snapped a photo of it to inspect the alignment:

<figure class="my-8 max-w-md mx-auto">
  <button
    type="button"
    class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
    aria-label="Enlarge physical Canon SELPHY CP1500 photo strip print"
    aria-haspopup="dialog"
    data-lightbox-src="/mimicbooth-print-cp1500.jpg"
    data-lightbox-alt="A freshly printed 4x6 Canon SELPHY CP1500 sheet held by hand, showing two 2x6 festive photo strips with Dialogue Joyeuses Fêtes 2026 banners and Roulette holiday backgrounds"
    data-lightbox-caption="First physical CP1500 print from the Dialogue holiday party. The bottom dotted perforation clipped the banner slightly and the right column had almost no outer margin, both fixed in MB-054."
  >
    <img src="/mimicbooth-print-cp1500.jpg" alt="Physical Canon SELPHY CP1500 dual 2x6 photo strip print held in hand" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
    <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge photo</span>
  </button>
  <figcaption class="mt-2 text-center text-xs sm:text-sm text-slate-500">
    Real CP1500 print from the Dialogue holiday party. Spotting the bottom perforated tear line clipping the banner and the missing right margin drove <code>MB-054</code>.
  </figcaption>
</figure>

Overall it came out great, except for two physical printer quirks you could see immediately on paper:
1. The CP1500's **bottom perforated tear line** clipped a few millimeters off the bottom of the *Joyeuses Fêtes* banner, even though there was unused white space right above it.
2. Symmetric `36 px` margins on each half left a wide `72 px` gap in the middle (where there is no overscan) while outer overscan and a slight right feed shift ate almost the entire margin on the right column.

That single photo turned into `MB-054`: moving the `600×420` banner up to leave a `72 px` (~6 mm) bottom safe margin above the dotted line, and shifting both photo columns inward toward the center (`56 px` outer margins on left and right, `48 px` center gutter), backed by pixel-level tests and shipped in Build 9.

---

## 4. Takeaways and What's Next

1. **Remote coding-agent setups work when the architecture does the heavy lifting.** Running `herdr` on a Mac mini at home and connecting via `heelr` over Tailscale from Saint Martin felt predictable because `MimicBoothCore` had 174 fast tests, strict `AGENTS.md` file-scope limits, and automated Simulator and Release archive checks.
2. **Fast code generation still depends on human testing and judgment.** Across 50 logged runs, coding agents spent **6.9 hours of active execution time** writing roughly 26,000 lines of Swift and TypeScript. Every important product call (tracking down the Release-only Swift 6 crash, adding 4-set dual-strip pairing, splitting custom footers per format, adding retroactive AI backgrounds in Gallery, and calibrating CP1500 paper margins) came from physically testing the app and using it at an actual event.
3. **Offline-first pays for itself immediately.** Venue Wi-Fi is unreliable. Treating durable local storage as the baseline meant a printer network issue did not ruin the night.

### Want to Try MimicBooth?
MimicBooth is currently on **TestFlight**. If you have a holiday party or team event coming up and want to try it on your iPad (or iPhone), **[reach out on my contact page](/contact)** and I will gladly send an invite.

My plan from here is to do a **free release** and **publish the source code** so anyone who wants to self-host can bring their own **Cloudflare Workers + R2 + D1** setup for digital sharing. I am also thinking about offering a **paid hosted option** for people who want a no-fuss setup without touching Cloudflare or API keys.

You can browse the full feature list on the **[MimicBooth project page](/projects/mimicbooth)**, or read the earlier experiment in **[Building DiskGoblin with Coding Agents](/blog/building-diskgoblin-software-factory)**.

---

<details class="mt-8 rounded-xl border border-slate-200 bg-slate-50 px-5 py-4">
<summary class="cursor-pointer font-semibold text-slate-900">Appendix: 50-Run Agent Telemetry Summary &amp; Methodology Caveats</summary>

### Scope of Recorded Telemetry

The MimicBooth telemetry ledger (`docs/experiments/runs/*.json`) contains **50 schema-validated JSON records** spanning `MB-001` through `MB-054` (November 8 to December 20, 2026). The initial architecture and backlog setup (`MB-000`) and a small number of manual or maintenance PRs are outside the 50-run coding-agent ledger.

### Cohort Summary

| Harness | Provider / Model | Runs | First-PR Acceptance | Eventual Acceptance | Median Active Min | Mean Active Min | Total Active Min |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Codex CLI** | `openai/gpt-6.1-sol` | 31 | 30 / 31 (96.8%) | 31 / 31 (100%) | 4.6 | 6.4 | 198.9 |
| **OpenCode** | `openrouter/deepseek/deepseek-v4.1-flash-1017` | 19 | 18 / 19 (94.7%) | 19 / 19 (100%) | 8.5 | 11.4 | 216.4 |
| **Combined** | All models | **50** | **48 / 50 (96.0%)** | **50 / 50 (100%)** | **5.2** | **8.3** | **415.4 (6.9 h)** |

### Important Methodological Caveats

- **Task-routing confounding:** Just like on DiskGoblin, tasks were routed by shape rather than assigned randomly. Harder SwiftUI/AVFoundation integration, Swift 6 concurrency debugging, CoreGraphics composition, and multi-screen UI features were mostly routed to Codex (`gpt-6.1-sol`), while bounded domain modules, validators, outbox components, relay endpoints, and release docs were often routed to OpenCode (`deepseek-v4.1-flash-1017`). Treat this table as an operational log rather than a controlled model benchmark.
- **What "active minutes" excludes:** Recorded wall-clock execution measures only the time between dispatching an implementation agent into a prepared worktree and the agent finishing its local verification gates. It excludes human time spent writing specs, reviewing diffs, inspecting TestFlight `.ips` crash logs, testing on physical iPads, iPhones, and the Canon CP1500, designing custom holiday banners, and cutting signed TestFlight archives.
- **Non-first-PR runs:** The two runs not accepted on the first pass were `MB-008` (OpenCode needed one automated repair pass) and `MB-053` (Codex passed all build gates on the first try, and during PR review I asked for a small polish pass to use `record.templateKind` when re-rendering older sessions after an event template change).

</details>

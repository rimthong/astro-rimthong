---
title: 'Building MimicBooth with Coding Agents: From a Beach in Saint Martin to a Holiday Party'
excerpt: 'What happened when I took my coding-agent software factory out of a pure-software sandbox and into iOS cameras, Swift 6 TestFlight crashes, Canon CP1500 dye-sub printers, and a real company holiday party — orchestrated remotely from Saint Martin.'
publishDate: 'Dec 20 2026'
isFeatured: true
featureImage:
  src: '/mimicbooth-beach-coding.jpg'
  alt: 'Alexandre Rimthong smiling over a black MacBook Air on a wooden beach picnic table in Saint Martin surrounded by palm trees, sand, a hammock, and beach calisthenics bars'
  caption: 'Cutting a MimicBooth TestFlight release from a wooden picnic table in Saint Martin between workout sets on the beach.'
seo:
  title: 'Building MimicBooth with Coding Agents from the Beach'
  description: 'Building an offline-first iPad photo booth with coding agents remotely from Saint Martin — and the physical-world moments where human judgment still mattered.'
  image:
    src: '/mimicbooth-beach-coding.jpg'
  pageType: 'article'
---

After **[building DiskGoblin with coding agents](/blog/building-diskgoblin-software-factory)**, I had a harder question in mind.

DiskGoblin was a clean, deterministic software sandbox: a Rust filesystem scanner and a React treemap. No camera hardware, no mobile code signing, no printers, no party guests tapping an iPad after two drinks.

So I picked a real itch to scratch. Every time I looked at iPad photo booth apps for an occasional party or work event, the options were either clunky, missing basic features I wanted, or priced like enterprise SaaS subscriptions. I wanted an offline-first iPad photo booth with playful personality, AI virtual backgrounds, animated GIFs, smart Canon SELPHY CP1500 printing, and optional self-hosted digital sharing — built in time for our company holiday party.

That became **[MimicBooth](/projects/mimicbooth)**. Over six weeks (November 8 to December 20, 2026), I shipped **54 scoped issues (`MB-000`–`MB-054`)**, **73 pull requests**, **50 logged coding-agent runs**, **174 automated core tests**, and **9 TestFlight builds** — finishing the final sprint remotely from a beach in **Saint Martin** the week before our **Dialogue Joyeuses Fêtes 2026** holiday party.

Here is how the remote setup worked, where physical reality humbled the agents, and why human judgment turned out to be the real bottleneck.

---

## 1. The Final-Week Sprint from a Beach in Saint Martin

The headline setup sounds slightly absurd, so let's make it concrete: I didn't spend six weeks on vacation (sadly!) — I was in **Saint Martin** for the final week before the party, and I was not trying to run Xcode builds over spotty beach Wi-Fi.

My **Mac mini** stayed plugged in at home running **herdr**, which I accessed remotely from my phone on the beach using **heelr** over **Tailscale**. When I needed to cut a signed TestFlight build or inspect an archive, I opened my **MacBook Air** at a picnic table; the rest of the time, I was reviewing specs, triaging issues, and dispatching agent runs from my phone between sets on the beach calisthenics bars.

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
    The async loop in Saint Martin: dispatch a scoped issue to the Mac mini at home via heelr over Tailscale, knock out a set on the beach bars, walk back to review the PR.
  </figcaption>
</figure>

The only reason an async phone-from-the-beach workflow functioned at all was the same separation of roles I used on DiskGoblin:

- **Architect & Orchestrator (me + Antigravity):** Wrote `docs/architecture.md`, six Architecture Decision Records (`ADR-001` through `ADR-006`), `AGENTS.md`, and bounded issue specifications (`docs/backlog/MB-XXX-*.md`), reviewed diffs, and managed merges.
- **Implementation Coding Agents (dispatched into isolated Git worktrees `.worktrees/MB-XXX` on the Mac mini):**
  - **Codex CLI (`openai/gpt-6.1-sol`):** 31 logged runs (stateful SwiftUI/AVFoundation integration, concurrency fixes, CoreGraphics composition, storage/portability, and UI features).
  - **OpenCode (`openrouter/deepseek/deepseek-v4.1-flash-1017`):** 19 logged runs (bounded domain modules, validators, outbox logic, relay endpoints, and documentation/release slices).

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

## 2. Architecture That Survives Remote Agent Work

Mobile apps are notoriously harder for autonomous agents than CLI tools because you cannot unit-test an `AVCaptureSession` or an AirPrint dialog in headless CI. The trick was designing hard boundaries up front so 90% of the logic could be verified deterministically in seconds:

1. **Pure Swift 6 Core (`Packages/MimicBoothCore`):** Domain models, the booth session state machine, EXIF orientation math, CoreGraphics strip/GIF/300-DPI print sheet composers, Vision + chroma-key background replacement, atomic `EventStore` persistence, portable event bundles, and the delivery outbox. It is forbidden from importing `SwiftUI` or `AVCaptureSession`, and every PR must pass `swift test --package-path Packages/MimicBoothCore` (**174 unit and integration tests**).
2. **Thin Native Shell (`apps/MimicBoothApp`):** Generated via XcodeGen from `project.yml` (agents never hand-edit `.xcodeproj` XML) and verified on every UI PR with `./scripts/verify-ios-sim.sh` plus `./scripts/archive-testflight.sh --verify-only`.
3. **Offline-First & Relay-Held Secrets (`ADR-003`, `ADR-004`):** Capture, composition, and local durability work 100% offline. Optional digital sharing (expiring QR links, Email via Resend, SMS via Twilio, Slack, and Discord) runs through a lightweight **Cloudflare Workers + private R2 + D1** relay (`services/mimicbooth-relay`) so provider API keys never touch the iPad or exported event bundles.

```bash
# Every PR had to clear these local gates in an isolated worktree
swift test --package-path Packages/MimicBoothCore
./scripts/verify-ios-sim.sh
./scripts/archive-testflight.sh --verify-only --overwrite
```

That gave the agents fast, deterministic feedback. Across **50 logged runs**, **48 were accepted on the first PR (96%)**, with a median active execution time of **5.2 minutes** per issue.

And then I actually put the app on my phone, my iPad, and a Canon printer — and reality immediately pushed back.

---

## 3. Four Moments Where Physical Reality Humbled the Factory

Our initial architecture (`MB-000`) laid out 17 issues. In the end, MimicBooth took **54 issues**. Those extra 37 issues were not scope creep — almost every single one came from **physically holding the device, using the app like a guest, and running it at a real party**.

### Moment 1: The Release-Only Swift 6 Crash That Simulator Never Caught (`MB-043`)
Build `0.1.0 (1)` passed every unit test, compiled cleanly for Simulator, and cleared Release archiving. The second I opened it from TestFlight on my physical iPhone, it crashed immediately.

I pulled the raw `.ips` analytics crash log off my phone and fed it to the orchestrator. Thread 12 (`com.apple.SwiftUI.AsyncRenderer`) had hit a `SIGTRAP` inside `_dispatch_assert_queue_fail` called from `-[UIDynamicProviderColor _resolvedColorWithTraitCollection:]`. The culprit: `enum BrandTokens` had been annotated `@MainActor`, which made Swift 6 insert a MainActor executor assertion inside the dynamic `UIColor` provider closure — and SwiftUI resolves dynamic colors **off the main thread** on `AsyncRenderer` in Release builds.

Removing `@MainActor` from `BrandTokens` and marking `adaptive(light:dark:)` `nonisolated` fixed it completely, and we verified zero MainActor assertions remained in the Release dSYM disassembly before shipping Build 2. No simulator test would ever have caught that.

### Moment 2: Real Usage Exposed Product Flaws Upfront Specs Missed (`MB-044`–`MB-051`)
Once the app was running in my hands on iPad, practical UX issues popped up immediately:
- **Tall-strip hit-testing bug (`MB-044`):** In Host Gallery, tapping a 3-shot strip with an animated GIF only worked if you tapped the date label, not the photo itself — because SwiftUI's `.scaledToFill()` thumbnail overflowed its visual clip bounds and intercepted gestures weirdly. Isolating the image inside a fixed `.overlay` with `.allowsHitTesting(false)` and `.contentShape(...)` fixed it.
- **The Canon CP1500 identical-strip problem (`MB-045`–`MB-046`):** Dye-sub 4×6" printers print two 2×6" strips side-by-side that you cut apart. Normally you just get two identical copies. That felt wasteful — so we added multi-set visits (guests can take up to 4 sets in one turn and pair *any two different sets* onto one 4×6" sheet, or pair any two past sessions from Host Gallery).
- **Custom strip footers across incompatible aspect ratios (`MB-048`–`MB-051`):** Replacing the generated title/logo footer with a custom PNG/JPEG banner worked great — until I uploaded a `600×420` (1.4:1) banner for Dual 2×6" printing and watched the top get cropped off on the wider `900×395` (2.3:1) digital strip. That drove **per-print-format footer overrides** (`Digital`, `Dual 2×6"`, `4×6" Collage`, `4×6" Full Photo`) plus a multi-format Live Preview switcher right in the Event Editor.

<figure class="my-8">
  <button
    type="button"
    class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
    aria-label="Enlarge MimicBooth iPad app three-screen showcase"
    aria-haspopup="dialog"
    data-lightbox-src="/mimicbooth-showcase.jpg"
    data-lightbox-alt="Three MimicBooth iPad screenshots showing the Guest Mode attract screen, the Roulette virtual backgrounds Review screen, and the Dual 2x6 print pairing modal"
    data-lightbox-caption="MimicBooth on iPad: Guest Mode attract screen, Roulette AI virtual backgrounds on Review, and Dual 2×6 inch print pairing with a custom Joyeuses Fêtes 2026 footer."
  >
    <img src="/mimicbooth-showcase.jpg" alt="MimicBooth iPad showcase showing Attract, Roulette Review, and Dual 2x6 Print Preview screens" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
    <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click or press Enter to enlarge screenshot</span>
  </button>
  <figcaption class="mt-2 text-center text-xs sm:text-sm text-slate-500">
    Left to right: Guest Mode attract screen, Review screen with Roulette AI virtual backgrounds, and pairing Set 1 + Set 2 onto one 4×6" print sheet.
  </figcaption>
</figure>

### Moment 3: Party Night, Venue Wi-Fi, and the Surprise Hit (`MB-052`–`MB-053`)
We brought the iPad to our **Dialogue holiday party** — and the booth was a hit. People loved the countdown, the animated loops, and the festive Roulette virtual backgrounds. The sleeper favorite for a work party turned out to be **one-tap Post to Slack** (something I hadn't really seen in off-the-shelf photo booth apps — watching strips roll live into the company party channel gave the booth instant energy across the room).

Of course, real-world event ops struck right on cue: the **printer wouldn't cooperate with the venue network** that night.

Because MimicBooth was designed **offline-first** (`ADR-003`), it still saved the day — nobody lost a single photo, and every raw original and rendered strip stayed safely on the iPad so I can print strips on request afterward. When I sat down with my Canon CP1500 at home to test printing from **Host Gallery → Pair Strips**, I immediately noticed a gap: `SessionRecord` hadn't persisted which virtual background each guest had picked, and Pair Strips didn't let me add or change virtual backgrounds!

Two issues later (`MB-052` and `MB-053`), sessions save their render settings durably, and Host Gallery lets you swap photo filters or **retroactively apply Apple Vision AI Person Cutout + virtual backgrounds** to already-captured photos right inside Pair Strips and Session Detail.

<figure class="my-8 max-w-sm mx-auto">
  <button
    type="button"
    class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
    aria-label="Enlarge MimicBooth Post to Slack sharing screenshot"
    aria-haspopup="dialog"
    data-lightbox-src="/mimicbooth-sharing.jpg"
    data-lightbox-alt="MimicBooth Guest Mode sharing screen showing Send by Email, Text me the link, Post to Slack confirmation message, and Post to Discord"
    data-lightbox-caption="One-tap Post to Slack was a huge hit at the company holiday party — strips drop straight into the event channel while bot tokens stay safely on the Cloudflare relay."
  >
    <img src="/mimicbooth-sharing.jpg" alt="MimicBooth Guest Mode sharing screen with Post to Slack confirmation" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
    <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click to enlarge screenshot</span>
  </button>
  <figcaption class="mt-2 text-center text-xs sm:text-sm text-slate-500">
    One-tap <strong>Post to Slack</strong> turned out to be the sleeper hit of the work party.
  </figcaption>
</figure>

### Moment 4: Calibrating Paper with a Phone Photo (`MB-054`)
Once I printed the first real paired strips on the Canon SELPHY CP1500, I held the sheet up to the light and snapped a phone photo:

<figure class="my-8 max-w-md mx-auto">
  <button
    type="button"
    class="group relative block w-full cursor-zoom-in rounded-2xl focus:outline-none focus-visible:ring-2 focus-visible:ring-primary focus-visible:ring-offset-2"
    aria-label="Enlarge physical Canon SELPHY CP1500 photo strip print"
    aria-haspopup="dialog"
    data-lightbox-src="/mimicbooth-print-cp1500.jpg"
    data-lightbox-alt="A freshly printed 4x6 Canon SELPHY CP1500 sheet held by hand, showing two 2x6 festive photo strips with Dialogue Joyeuses Fêtes 2026 banners and Roulette holiday backgrounds"
    data-lightbox-caption="First physical CP1500 print from the Dialogue holiday party. Look closely at the bottom dotted perforation clipping the banner and the tight right edge — both fixed in MB-054."
  >
    <img src="/mimicbooth-print-cp1500.jpg" alt="Physical Canon SELPHY CP1500 dual 2x6 photo strip print held in hand" class="w-full h-auto rounded-2xl shadow-md transition duration-200 group-hover:shadow-lg" loading="lazy" decoding="async" />
    <span class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-slate-600 group-hover:text-primary">Click or press Enter to enlarge photo</span>
  </button>
  <figcaption class="mt-2 text-center text-xs sm:text-sm text-slate-500">
    Real CP1500 print from the Dialogue holiday party. Spotting the bottom perforated tear line clipping the banner and the zero-margin right column drove <code>MB-054</code>.
  </figcaption>
</figure>

The print looked great overall — *except* two physical dye-sub quirks jumped right off the paper:
1. The CP1500's **bottom perforated tear line** clipped the bottom few millimeters of the *Joyeuses Fêtes* banner (even though there was plenty of unused white buffer right above the banner).
2. Because there is zero overscan in the center of a 4×6" sheet (`x = 600`) while outer edges get overscan plus a slight rightward paper-feed bias, symmetric `36 px` margins gave a huge `72 px` center gap and **nearly zero margin on the right edge**.

Feeding that single phone photo back into the loop led directly to `MB-054`: lifting the `600×420` banner up to add a `72 px` (~6 mm) bottom safe margin above the perforation, and mirroring both photo columns symmetrically inward (`56 px` outer left/right margins, `48 px` center gutter) — verified with pixel-level unit tests and shipped in Build 9.

---

## 4. What This Taught Me (And What's Next for MimicBooth)

1. **Remote agentic coding works — *if* the architecture absorbs the distance.** Running `herdr` on a Mac mini at home and steering it via `heelr` over Tailscale from Saint Martin only felt calm because `MimicBoothCore` had 174 fast deterministic tests, strict `AGENTS.md` scope boundaries, and automated Simulator + Release archive gates.
2. **Agent velocity doesn't replace physical-world judgment.** Across 50 logged runs, coding agents spent only **6.9 hours of active execution time** producing ~26,000 lines of Swift and TypeScript. Every single major product leap — fixing the Release-only Swift 6 color crash, inventing 4-set dual-strip pairing, adding per-format custom footers, making Gallery virtual backgrounds retroactive, and calibrating CP1500 tear-line margins — came from **physically holding the iPad, throwing a real party, and looking at real paper**.
3. **Offline-first is a feature, not an edge case.** Venue Wi-Fi will betray you. Treating local disk durability as the primary contract turned a printer-network hiccup into a non-event.

### Want to Try MimicBooth?
MimicBooth is currently on **TestFlight**. If you have a holiday party, birthday, or team event coming up and want to test it on your iPad (or iPhone), **[reach out on my contact page](/contact)** and I'll happily send you a TestFlight invite.

From here, my plan is to ship a **free public release** and **open-source the codebase** so anyone technical can bring their own **Cloudflare Workers + R2 + D1** hosting for the optional digital sharing relay — and I'm also exploring a **paid, hosted option** for people who just want a no-fuss setup without touching Cloudflare or API keys.

You can check out the full feature overview on the **[MimicBooth project page](/projects/mimicbooth)**, or read how this workflow started in **[Building DiskGoblin with Coding Agents](/blog/building-diskgoblin-software-factory)**.

---

<details class="mt-8 rounded-xl border border-slate-200 bg-slate-50 px-5 py-4">
<summary class="cursor-pointer font-semibold text-slate-900">Appendix: 50-Run Agent Telemetry Summary &amp; Methodology Caveats</summary>

### Scope of Recorded Telemetry

The MimicBooth telemetry ledger (`docs/experiments/runs/*.json`) contains **50 schema-validated JSON records** spanning `MB-001` through `MB-054` (November 8 to December 20, 2026). The initial architecture & backlog setup (`MB-000`) and a small number of manual/maintenance PRs are outside the 50-run coding-agent ledger.

### Cohort Summary

| Harness | Provider / Model | Runs | First-PR Acceptance | Eventual Acceptance | Median Active Min | Mean Active Min | Total Active Min |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Codex CLI** | `openai/gpt-6.1-sol` | 31 | 30 / 31 (96.8%) | 31 / 31 (100%) | 4.6 | 6.4 | 198.9 |
| **OpenCode** | `openrouter/deepseek/deepseek-v4.1-flash-1017` | 19 | 18 / 19 (94.7%) | 19 / 19 (100%) | 8.5 | 11.4 | 216.4 |
| **Combined** | — | **50** | **48 / 50 (96.0%)** | **50 / 50 (100%)** | **5.2** | **8.3** | **415.4 (6.9 h)** |

### Important Methodological Caveats

- **Task-routing confounding:** Just like on DiskGoblin, tasks were intentionally routed by shape rather than assigned randomly. Harder SwiftUI/AVFoundation integration, Swift 6 concurrency debugging, CoreGraphics composition, and multi-screen UI features were predominantly routed to Codex (`gpt-6.1-sol`), while bounded domain modules, validators, outbox components, relay endpoints, and compliance/release docs were often routed to OpenCode (`deepseek-v4.1-flash-1017`). Treat the table as an operational log, not a controlled model benchmark.
- **What "active minutes" excludes:** Recorded wall-clock execution measures only the time between dispatching an implementation agent into a prepared worktree and the agent finishing its local verification gates. It intentionally excludes human time spent writing specs, reviewing diffs, debugging TestFlight `.ips` crash logs, running physical iPad/iPhone and Canon CP1500 tests, designing custom holiday banners, and cutting signed TestFlight archives.
- **Non-first-PR runs:** The two runs not accepted on the first pass were `MB-008` (OpenCode required one automated repair pass) and `MB-053` (Codex passed all build gates on the first try, and during PR review I requested a quick polish pass to preserve `record.templateKind` when re-rendering older sessions after an event template change).

</details>

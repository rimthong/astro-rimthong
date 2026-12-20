---
title: Projects
featureImage:
  src: '/post-8.webp'
  alt: Abstract art picture, maybe capturing the complexity of projects?
seo:
  title: Projects
  description: What I'm currently fiddling with — open-source tools, autonomous software factories, engineering and personal agentic recipes, and maker builds.
  image:
    src: '/post-8.jpg'
---

# Projects

This page is my workbench. What's on it shifts with what I'm building, breaking, or curious about — open-source tools, autonomous software factory experiments, engineering and personal agentic recipes, maker projects, and a few things on the back burner. If something here is useful to you, [let's talk](/contact).

## Now

I'm building **Rimcorp**, my consulting practice focused on agentic engineering work — the tedious parts of running engineering (cost attribution, security posture, infra hygiene, daily ops) automated into one-command digests that leave the judgment to the human. Drawing on 25 years in engineering (IC to leadership), the recipes below are born from my day-job work as an engineering leader; Rimcorp is the practice I turn them into. If that's adjacent to a problem you're solving, the [services page](/services) is the starting point.

## Open-source & software factory builds

- **[MimicBooth](/projects/mimicbooth)**: *Offline-first iPad photo booth.* Built to scratch an itch after finding existing photobooth apps clunky or overpriced for occasional parties. Features 3 layouts + animated GIFs, Apple Vision AI / greenscreen virtual backgrounds with Roulette mode, smart dual 2×6" strip pairing for Canon SELPHY CP1500 printers, per-format custom strip footers, Host PIN kiosk isolation, and an optional self-hosted Cloudflare Workers + R2 + D1 sharing relay (including one-tap Post to Slack). Currently in **TestFlight** (reach out for a holiday party invite); planning a free open-source release plus an optional hosted tier. *[Project page](/projects/mimicbooth) · [Building MimicBooth with Coding Agents](/blog/building-mimicbooth-with-coding-agents)*
- **[DiskGoblin](/projects/diskgoblin)**: *See what's gobblin' your disk space, from the terminal to the treemap.* A read-only, symlink-safe, hard-link-aware disk space analyzer written in Rust with a terminal CLI, a localhost browser view (`diskgoblin --ui`), and a macOS desktop app (`DiskGoblin.app`) wrapping a dark React and `d3-hierarchy` workspace in `AppKit` and `WKWebView`. I also built it as a structured coding-agent experiment with an in-repo telemetry evaluator (`factory_eval`) tracking run durations, repair loops, and costs. *[Project page](/projects/diskgoblin) · [Building DiskGoblin with Coding Agents](/blog/building-diskgoblin-software-factory) · [GitHub](https://github.com/RimCorp/DiskGoblin)*

## Engineering agentic recipes

The current bench. Each one is a problem I kept solving manually, turned into a runnable recipe.

- **Cost & AI spend attribution** — where the money goes, what's drifting, who's spending what. Validated to ~1% of source-of-truth billing. *Tested.*
- **Security posture digest** — your security state in one report, with the false-positive playbook baked in so the noise doesn't drown the signal. *Tested.*
- **Silent-failure watchdog** — backups, data, infra — the things that don't alert until catastrophe. The quietest recipe is the most important one. *Tested.*
- **Daily ops roll-up** — start the day with what to look at, not what to discover. NEW vs CHRONIC vs threshold-candidate framing so signal doesn't drown in the chronic backlog. *Tested.*

The pattern across all of them: a script that queries the source of truth, plus a memory file that carries the team's noise-filtering rules. The script is replaceable; the memory file is the moat.

## Personal agentic recipes

Same instinct, applied to my own data. The goal isn't dashboards — it's the agent making the call and telling me what to look at.

- **Health pipeline** — pulling data from my fitness tracker and workout log into a personal operating system so trends and baselines are visible, not guessed. *Running daily.*

## Maker

Hardware and electronics. Different muscles, same fiddler's instinct.

- **Burning Man lighting rig** — Arduino-powered music-reactive addressable LEDs, worn on the playa. Microphone input, self-adjusting algorithm that stayed sane in loud noise. Survived the dust, didn't quite survive the ride home. *Complete, 2024.*
- **CharcutePi** — Raspberry Pi + relays + camera, rigged into a wine fridge to make a charcuterie curing chamber. The fundamentals work; the implementation needs a rewrite after an unfortunate beer incident. *In progress, rewriting.*

## Back burner

- **The Summarizer** — an early attempt at aggregating and summarizing tech newsletters so I could read less and know more. I'll come back to this one, but the landscape has moved (workflow tools like n8n, modern models) and the original approach needs a rethink. *Paused, not abandoned.*

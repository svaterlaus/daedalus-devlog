---
title: "Welcome to the Daedalus Initiative Devlog"
date: 2026-07-06
draft: false
tags: ["announcement"]
summary: "Why this devlog exists, what Daedalus Initiative is, and what to expect from future posts."
---

Hi — I'm Spencer, and I'm building **Daedalus Initiative**: a 2D side-scrolling, cooperative space sim that pairs Kerbal Space Program–grade rocket engineering with fully mineable, 360° planetoids.

This devlog is where I'll post development updates as they happen: what's working, what broke, and the design decisions along the way. It's meant to be quick and informal — closer to a build log than a polished newsletter.

## What's the game about?

You and your friends are autonomous **interstellar exploration probes**, coasted into an uncharted star system on the last of your antimatter fuel. To continue the mission, you have to mine, refine, build, and fly your way to producing enough antimatter to refuel and depart for the next star.

A few of the pillars:

- **Physics-driven rockets** — design from modular parts, fabricate them on a 3D printer platform, with real center-of-mass/center-of-thrust, Δv budgets, and atmospheric vs. vacuum Isp.
- **Patched-conics flight** — on-rails celestial bodies, a single dominant sphere of influence per ship, atmospheres with drag and reentry heat.
- **360° planet mining** — destructible, 0.5 m block terrain around fully-wrapped planetoids; refine raw ores into elements, then print rockets and buildings.
- **Resource-gated progression** — no research lab; the elements you can reach *are* the tech tree.
- **Robot survival** — you're an autonomous robot managing power and heat, printing body upgrades you can lose on death.
- **Honest co-op** — single-pilot ships, an authoritative host, and unanimous time-warp with real rules.

It draws heritage from KSP for the orbital mechanics and engineering satisfaction, and from 2D survival/physics games for the side-on terrain and outpost building.

## Where things stand

The project is early — right now I'm working through the foundational orbital mechanics: a hand-authored solar system with on-rails Kepler propagation for celestials, and single-SOI gravity for dynamic bodies like ships and debris. Player-controlled flight, surface mining, and the printer/refiner industry chain are next up.

## Following along

- New posts show up on the [Posts](/posts/) page, and there's an [RSS feed](/index.xml) if you'd rather subscribe that way.
- If you'd like updates by email instead (no GitHub account needed), there's a [Subscribe](/subscribe/) page.
- Comments on each post are open to anyone with a GitHub account, and go through this repo's GitHub Discussions.

More soon.

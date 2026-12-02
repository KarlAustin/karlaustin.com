---
title: "Selling 2000s tech at 2020s prices"
date: 2026-12-01T20:03:00Z
draft: false
tags: ["development", "legacy-systems", "hosting", "agency-life"]
categories: ["Opinion"]
description: "A client paid £100k for an ASP Classic app in 2021 with a promise it would last 30 years. Five years later, it is already dead."
---

An agency got in touch with us recently about hosting a system for a potential client of theirs. It's a fairly straightforward line-of-business app: basic inventory management, creating and filling in tick-sheets for service checks, and scheduling those checks based on hours used.

The client paid another agency £100,000 for this. That's a serious chunk of money for what is essentially a CRUD app with a bit of scheduling logic, so we went in expecting something reasonably modern.

When we actually looked at what we were being asked to host, we found it was written in ASP Classic.

## Twenty years behind the curve

To put that into perspective, this software was commissioned and built five years ago, in 2021.

ASP Classic hit version 3.0 in 2000, and Microsoft replaced it with ASP.NET in 2002. By 2021, the tech was already 21 years old - old enough to legally drink in both the UK and the USA. No developer with a conscience would pick it for a brand-new build.

The client wasn't completely green when they signed the contract, either. Because this system was going to be central to running their business, they specifically asked the original developers how long it would last. They were assured it would comfortably do them 20 to 30 years.

Even setting aside the fact that ASP Classic was already an antique when they wrote a single line of code, Microsoft is actively killing off VBScript in Windows. That 30-year lifespan hasn't even made it to year six.

## The inevitable rewrite

Fast forward to now, and the client wants some new features added. Unsurprisingly, they've hit a wall.

Trying to bolt modern features onto a Classic ASP codebase is grim at the best of times, and finding developers willing to touch VBScript in 2026 is next to impossible. The codebase is brittle, the tooling doesn't exist, and nobody wants to go near it.

So, what's the fix? The client is having to pay to have the entire thing built again from scratch. By the time the new version is scoped, written, and rolled out, their £100k "30-year investment" will have lasted roughly six years.

## How do they get away with it?

It genuinely winds me up how some agencies stay in business pulling stunts like this. It relies entirely on the client not knowing what's under the bonnet:

- **Non-technical buyers -** A business owner paying for an inventory and service-check tool doesn't know the difference between ASP Classic, .NET, or a pile of scripts held together with gaffer tape. They just see a working web page in their browser.
- **Half-truths -** Telling a client "it runs on Microsoft IIS, which is enterprise-grade and backed by Microsoft" is technically true, even if it completely glosses over the dead scripting engine sitting on top of it.
- **Disowning the mess -** By the time the technical debt catches up with them five or six years later, the original agency has long since banked the cash and washed their hands of it. They won't touch it, won't host it, and won't extend it - which is the entire reason the client has ended up knocking on another agency's door, and subsequently ours, just to keep the lights on while a replacement is built.

If we sold a server build promising it would last three decades and it fell over in five years, we'd rightly get torn to shreds. In some corners of the dev world, it seems, you just cash the cheque and walk away.

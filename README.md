<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Cancelo. Know what leaving costs. iOS app" width="100%">
</picture>

# Cancelo

Cancelo is a free iOS app that tells you what leaving a subscription or contract takes: how long the notice period is, which charges you still owe, and the day you have to act.

**[Cancelo on the App Store](https://apps.apple.com/de/app/cancelo-cancel-in-time/id6792471116)**

This repository is a write-up. The code is private.

![Dashboard, a subscription being cancelled, and the calendar](assets/screens.png)

## What it does

Most subscription trackers show what you pay. Cancelo shows what it takes to get out.

- Every entry states its terms plainly, for example "cancel any time" or "three months' notice".
- When you decide to cancel, it works out the day your notice has to be in, the date you are out and the charges still due until then.
- It reminds you only about things you have decided to cancel: two weeks before, one day before and on the day.
- A calendar shows every charge and every notice date.

## How it is built

- Swift, SwiftUI and SwiftData
- Everything stays on the device. There is no account and no tracking, and a backup is a JSON file you export and import yourself.
- Tested for accessibility: VoiceOver, Dynamic Type, Reduce Motion and colour contrast

I designed and built it alone between June and September 2026. Version 1.0 has been on the App Store since 20 September 2026.

Support and privacy policy: [thedirtychewy.github.io/cancelo-site](https://thedirtychewy.github.io/cancelo-site/)

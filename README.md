# KhumKa — Net Income Per Shift Calculator

Internal idea key: **#550**. Product name for the UI: **KhumKa** ("khum ka" — Thai for "worth the shift").

## Overview

KhumKa is a mobile-first PWA for delivery riders and drivers. It solves one problem: after a full day of runs, riders often don't know their *real* profit once fuel and vehicle wear are subtracted. KhumKa takes total earnings, distance, hours, fuel cost, and vehicle wear for a shift and instantly shows net profit, profit per hour, and profit per kilometer.

Category: rider/driver productivity tool. Fidelity: hi-fi, interactive prototype. Platform: mobile app / PWA first, with a responsive desktop companion layout for wider screens.

## Files

- `net-income-calculator.dc.html` — **the working single-flow app.** Open this to actually use the product: calculate a shift, save it, view history, delete a record, retry a failed export, toggle language, and toggle the optional LINE notification setting. All state persists to `localStorage` in the browser, so it survives a reload.
- `net-income-calculator-overview.dc.html` — **frame overview.** All screens and states rendered separately, side by side, for design review: Home (populated + empty), Calculate (with a validation error shown), Shift Summary (profit), Error state (failed export + retry), Shift History, and the desktop companion layout. Nothing here is wired up — it's a static reference sheet of every screen.
- `assets/route-night-banner.png` — a generated illustration (night city skyline crossed by a dashed delivery route with start/end pins) used as the Home screen header banner. Palette matches the app (near-black, reflective lime green, off-white).
- `README.md` / `README.th.md` — this document, in English and Thai.

## How to open

Both `.dc.html` files are standalone — open either directly in a browser. No build step or server is required.

## How to use the app

1. **Home** — shows your average profit per hour (once you have saved shifts) and your most recent shifts. First-time users see an empty state instead.
2. **Calculate** — enter total earnings, distance driven, hours worked, fuel/charging cost, estimated vehicle wear (pre-filled with a sensible default, editable), and any other costs. A sticky bar shows a live estimated net profit as you type. Required fields are validated with inline error messages.
3. **Shift Summary** — shows the net profit, a full breakdown (earnings minus fuel, wear, and other costs), profit per hour and per kilometer, and — once you have prior shifts — a comparison against your average. From here you can save the shift, export a PDF summary, or start a new shift.
4. **Export retry demo** — the export action intentionally fails on the first attempt (simulating a network hiccup) and succeeds on retry, to demonstrate the app's error + retry handling without losing any data.
5. **History** — every saved shift, tap any card to reopen its summary (read-only, with a delete action).
6. **LINE notification (optional)** — a toggle on Home. When enabled, saving a shift also shows a "sent to LINE" confirmation toast (a mock — no real LINE account is connected in this prototype).

## Language switching

A language toggle button (globe icon, top bar / sidebar) switches the entire UI — labels, field names, validation errors, empty/error/success states, and sample data formatting (Thai dates use the Buddhist calendar; English uses the Gregorian calendar) — between Thai and English. The preference is remembered across reloads.

## Calculation logic

```
vehicle wear cost = distance × wear rate (THB/km, default 1.20, editable per shift)
total cost         = fuel cost + vehicle wear cost + other costs
net profit          = total earnings − total cost
profit per hour     = net profit ÷ hours worked
profit per km       = net profit ÷ distance driven
```

## Tweakable props (design-time)

The working app exposes three tweakable properties in the host's Tweaks panel:
- `lang` — initial language (Thai/English).
- `depreciationRateDefault` — the default vehicle-wear rate pre-filled in the calculator (0.5–3 THB/km).
- `showLineIntegration` — shows or hides the optional LINE notification card on Home.

## Naming rationale

The internal idea key `#550` / "net income per shift calculator" is a project-tracking label, not a product name. **KhumKa** was chosen as a short, natural-sounding Thai brand name that riders would actually say out loud, while the idea key is preserved here and in the sidebar footer for internal traceability.

## Limitations

- This is a front-end prototype: PDF export, LINE messaging, and notifications are simulated (toast confirmations / a deliberate fail-then-succeed retry demo), not wired to a real export pipeline, LINE Official Account, or push service.
- Data is stored only in the browser's `localStorage` on the current device — there is no account system, backend, or cross-device sync.
- The desktop layout is a responsive companion view of the same single-role app, not a separate admin/dashboard product.

## Screenshots

| Home | Calculate | Desktop companion |
| --- | --- | --- |
| ![KhumKa home](screenshots/net-income-calculator-home.png) | ![KhumKa calculate](screenshots/net-income-calculator-calculate.png) | ![KhumKa desktop](screenshots/net-income-calculator-desktop.png) |

## Repository

https://github.com/papayiw-git/net-income-calculator

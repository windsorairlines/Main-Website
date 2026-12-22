# Windsor Airlines (`windsorairlines.com`)

> **EMERGENCY GROUND STOP IN EFFECT — WASHINGTON DULLES INTL (IAD)**  
> All arrivals and departures remain stacked, packed, and racked per ATC Director Ed Trudeau. Sea-level ILS datum currently reads **-200 ft**.

A deadpan corporate airline parody website celebrating the Christmas Eve 1990 events of *Die Hard 2*. Built with vanilla HTML, CSS, and JavaScript for static hosting on GitHub Pages.

## Features

* **Dulles Airspace Freeze Modal:** Automatic emergency directive on load with a live holding-pattern fuel countdown and intercepted Runway 29L approach audio transcript.
* **Flagship Carrier Booking Widget:** Multi-tab **Book**, **Flight Status** (Flight WA 114 telemetry), **Check-In**, and **Manage Trips** interface.
* **Character Check-In Easter Eggs:** Enter last names `McClane`, `Gennero`, `Thornburg`, `Coleman`, `Trudeau`, `Barnes`, `Marvin`, or `Stuart` under the **Check-in** tab.
* **Live Christmas Eve Newsroom:** Filterable operational updates with automatic support for photos, GIFs, and looping `.mp4` movie clips.

## Project Structure

```text
windsor-airlines/
├── index.html       # Main airline layout & Ground Stop modal
├── styles.css       # Responsive flagship airline styling
├── script.js        # Interactive tabs, telemetry & CHRISTMAS_EVE_UPDATES feed
├── images/          # Optional folder for movie screenshots, GIFs, or .mp4 clips
└── readme.md        # Project documentation
```

## Posting Live Updates on Christmas Eve

1. Drop screenshots, `.gif` files, or short `.mp4` clips into the `images/` folder.
2. Open `script.js` and edit `CHRISTMAS_EVE_UPDATES` at the top of the file.
3. Add the relative path to `mediaSrc` (for example, `"images/mcclane-flares.gif"`), or uncomment the pre-written 10:32 PM Runway 29 finale block.
4. Commit and push to `main` to update the live feed.

## Disclaimer

This repository is a non-commercial comedy fan tribute parodying the fictional Windsor Airlines from *Die Hard 2* (1990). It is not a real airline, cannot book flights, and is unaffiliated with American Airlines, Washington Dulles International Airport, or 20th Century Studios.
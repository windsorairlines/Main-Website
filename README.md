# Windsor Airlines PLC (`windsorairlines.com`)

> *“We’re just like British Rail, luv—we may be late, but we get you there.”*

**Windsor Airlines PLC** is a comedy fan-tribute web experience parodying the fictional British flagship carrier from *Die Hard 2* (1990). Styled after a modern transatlantic airline portal in UK English, the site places visitors directly inside the Christmas Eve ground stop at Washington Dulles International Airport (`KIAD`)—complete with a live holding-pattern radar scope, an animated Northern Virginia Doppler blizzard, character Easter eggs, and a time-locked Press Office feed.

**Live Site:** [https://windsorairlines.com](https://windsorairlines.com)

---

## Features

* **Emergency Dulles Ground Stop Directive:** An interactive CAA/FAA Code Red modal and top advisory ribbon featuring a live petrol-fumes countdown, Runway 29L `-200 ft` ILS datum alerts, and intercepted `121.9 MHz` Dulles Approach radio transcripts.
* **Interactive Multi-Tab Airline Desk:**
  * **Book:** Search suspended transatlantic timetables (including Valverde extradition corridors and an optional `+£39.99` radar-altimeter surcharge).
  * **Flight Status:** Pull live cockpit telemetry for Windsor Flight `WA 114` or stacked holding traffic.
  * **Check-In Easter Eggs:** Retrieve bespoke boarding passes using booking reference `YIPPEE` alongside character surnames (`McClane`, `Thornburg`, `Coleman`, `Trudeau`, `Barnes`, `Marvin`, `Grant`, or `Stuart`).
  * **Manage Bookings:** Lodge compensation enquiries adjudicated under Clause 14.2 (*"Act of Colonel Stuart"*).
* **Dulles Approach ASR-9 Radar & NEXRAD Winter Doppler Scope:**
  * Near-fullscreen command centre powered by **MapLibre GL JS** and **VersaTiles** (`colorful-dark`) centred over `KIAD` (`38.9445° N, 77.4558° W`).
  * Rotating ASR-9 phosphor sweep beam projected over Dulles, cyan lat/lng radar gridlines, glowing Runway 29L/11R centreline, and Mercator-adjusted clockwise holding orbits for `WA 114` and partner codeshare `NE 0425`.
  * Animated four-tier NEXRAD winter storm contours (`LGT`, `MOD`, `HVY`, `SQUALL`) rendered beneath map labels, with live toggles and an automatic offline 2D `<canvas>` radar fallback if external map tiles are unreachable.
* **Time-Locked Christmas Eve Press Office:**
  * **Server-Synced Clock:** Anchors scheduled dispatches to the server's HTTP `Date` header via same-origin `HEAD` probes and `performance.now()`, deterring casual device-clock spoofing and failing closed until verified.
  * **Zero-Spoiler Standby Monitor:** Displays a `121.9 MHz` standby screen prior to the first scheduled drop and conceals unreleased cards and total dispatch counts while `showUpcomingTeasers` is disabled.
  * **Dulles CCTV Thumbnail Facade:** Renders lightweight CCTV camera overlays first and mounts YouTube players with explicit `&origin=` and `strict-origin-when-cross-origin` referrer attributes on click, helping avoid embedded player referrer errors across standard browsers.
* **British Corporate Identity:** Written in UK English (`EN-GB / £ GBP`) with an inline SVG Union Jack utility badge, adjustable hero photo scrim, and an 8-part Customer Enquiries FAQ accordion.

---

## Project Structure

```text
.
├── index.html          # Main markup, modals, radar shell & SVG iconography
├── styles.css          # 12-section master stylesheet (responsive tokens, hero scrim, radar UI)
├── script.js           # Embargo engine, booking/check-in handlers & MapLibre/Canvas radar loop
├── images/             # Hero carousel photography & "Windsor Difference" feature card artwork
└── site.webmanifest    # Favicon & PWA manifest metadata
```

---

## Press Office Configuration (`script.js`)

Scheduled newsroom behaviour is controlled via `NEWS_RELEASE_CONFIG` at the top of `script.js`. Behavior across configurations depends on the active `mode` and server clock availability:

| Property | Options | Behaviour |
| :--- | :--- | :--- |
| `mode` | `"schedule"` \| `"manual"` \| `"all"` | `"schedule"` unlocks dispatches at each `releaseAt` EST timestamp using HTTP server time; `"manual"` unlocks stages up to `releasedUpToStage`; `"all"` displays every dispatch for local QA. |
| `releasedUpToStage` | `1` – `7` | Highest stage number unlocked when running in `"manual"` mode. |
| `showUpcomingTeasers` | `false` \| `true` | `false` hides unreleased dispatches and total stage counts behind a `121.9 MHz` standby banner; `true` renders redacted embargo placeholders. |
| `defaultOrder` | `"newest"` \| `"chronological"` | `"newest"` places the latest breaking dispatch first; `"chronological"` sorts from first post to latest. |
| `remoteFeedUrl` | `""` or HTTPS endpoint | Optional external JSON endpoint (such as a Cloudflare Worker) for server-gated dispatch payloads. |

---

## Local Development

Serve the repository over a local HTTP server rather than opening `index.html` via `file://` so same-origin `HEAD` clock requests and embedded video `Referer` / `origin` headers behave as expected:

```zsh
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser. To stop the local server, press `Ctrl + C` in your terminal.

### Tuning the Hero Photo Overlay
To adjust the brightness of the background aircraft carousel behind the hero headline, edit the fourth (`alpha`) channel of the three `rgba(...)` stops inside `.hero-scrim` in **Section 03** of `styles.css`.

---

## Tech Stack

* **Frontend:** Vanilla HTML5, CSS3 (Custom Properties, Grid, Flexbox), and ES6+ JavaScript (no build step required)
* **Mapping & Radar:** [MapLibre GL JS v5.5.0](https://maplibre.org/) + [VersaTiles](https://versatiles.org/) vector basemap + HTML5 2D `<canvas>`
* **Hosting:** GitHub Pages

---

## Disclaimer

**WindsorAirlines.com** is a non-commercial comedy fan parody created in tribute to *Die Hard 2* (1990). It is not a real airline, cannot book air travel, and is unaffiliated with British Airways, American Airlines, the Metropolitan Washington Airports Authority, or 20th Century Studios.
# Horsehead Barrel Concierge — Materials & Components List (v1)

Layer one shopping list for the simplified **v1** of the **Mount Shasta Ranch B&B Horsehead Barrel Concierge**: a camera-free, swappable carved horse head on an oak barrel that answers ranch and Mount Shasta questions by voice during a session.

- **Feature spec:** `specs/018-horsehead-barrel-concierge/spec.md` in [noetl/iot](https://github.com/noetl/iot)
- **Physical build spec (layer two):** [`specs/018-horsehead-barrel-concierge/build-spec.md`](https://github.com/noetl/iot/blob/018-horsehead-barrel-concierge/specs/018-horsehead-barrel-concierge/build-spec.md) on branch `018-horsehead-barrel-concierge` (placement, wiring, mic gating, heights, acceptance checks)

All models below are **DRAFT** suggestions. The bill of materials and display size (D-5) and the head mount type (D-4) are owner decisions; nothing is bought before approval.

> **Privacy & Safety Rules (v1, Non-Negotiable):**
> - **No cameras anywhere** — not in the head, the barrel or the touch display. Camera-less hardware only (covering a camera does not count). LED eyes are simple diffuse LEDs.
> - **The only microphone is the array in the head**, and it is **unpowered outside a session** (hardware gate plus a "listening" indicator). The touch display and barrel have no mic.
> - **Public recording disclosure plaque** is required on the wall or a brass upright beside the barrel before any live voice use (California two-party consent / CIPA).
> - **Owner approval required** before purchasing hardware or making any ranch network change.

---

## 1. Oak Barrel & 1920s Found-Object Aesthetic

| Component | Suggested Specs & Notes | Where to Buy / Suppliers |
|---|---|---|
| **Wooden oak barrel** | Reclaimed full-size charred oak whiskey/wine barrel (~35 in tall). Keyed rear service door, internal chassis and steel base frame, rear vents, anti-tip restraint (D-10). Size and source are D-6. | **Oak Barrels Ltd**, **California wine barrel suppliers**, **Midwest Barrel Co.**, **Local ranch/winery surplus** |
| **Aged brass bands, straps & rivets** | 1/2–1 in flat brass strapping, dome-head rivets, antique brass patina (e.g. Jax Brass Darkener). Includes a **perforated brass band** across the head's forehead for the mic ports. | **McMaster-Carr**, **OnlineMetals**, **Ace Hardware**, **Amazon** (patina) |
| **Patinated copper ears & trim** | 20–24 gauge copper sheet, hemmed edges, riveted ear tabs, optional verdigris finish. | **McMaster-Carr**, **OnlineMetals**, **Rio Grande**, **Local metal shop** |
| **Recording-disclosure plaque** | Engraved brass/wood, at eye level on the wall or a brass upright beside the barrel. Wording is owner/legal decision D-8. | **Etsy** (engraved brass plaques), **Local trophy/engraving shop**, **PlaqueMaker** |
| **Unpowered signs & bell** | Emergency-guidance sign ("leave the area and call 911", tactile/Braille text), "if the horse is dark, ring the bell" sign, mechanical counter bell. Real phone numbers go on the sign only, never in git. | **Local engraving/sign shop**, **Amazon** (bell) |

---

## 2. Swappable Horse Head (Mic Array + Speaker + LED Eyes)

The head is **carved by a woodworker** and is **modular/swappable** (seasonal heads, refinishing, repair). It holds the mic array, the speaker and the LED eyes, wired through **routed channels** to one keyed connector.

| Component | Suggested Specs & Notes | Where to Buy / Suppliers |
|---|---|---|
| **Carved cylindrical head** | Hollowed turned/laminated hardwood blank, ~8–10 in diameter, ~12–14 in long, lying muzzle-forward. Eyes and a mouth slit only; homemade/garage look, not realistic or scary. Routed wiring channels to the mic pocket, speaker box and eyes (~12 lb target). | **Local Siskiyou/Mount Shasta woodworker**, **Etsy** (custom woodcarving), **Woodcraft**, **Rockler** (blanks) |
| **Far-field microphone array** (in the head) | USB array, forehead pocket, ports aligned to the brass-band openings. ReSpeaker-class circular or a linear array (chosen at bench test BA-12). The only mic in the station. | **Seeed Studio**, **DigiKey**, **Mouser**, **Adafruit** |
| **Speaker** (in the head) | 3–5 W full-range 4/8 Ω driver in a sealed box behind the mouth slit; fire-rated baffle (UL 94 V-0 or mineral wool) between speaker and mic. | **Parts Express**, **Adafruit**, **DigiKey** |
| **LED eyes (NO CAMERAS)** | Warm amber/white diffused LEDs or WS2812B jewels behind frosted acrylic; slow fades only. Optional head "listening" glow on the mic rail. | **Adafruit**, **SparkFun**, **DigiKey** |
| **Head mount — bayonet** *(candidate, D-4)* | Metal lug ring on the barrel top cross-member; lower and twist ~30–45° to lock; keyed locking pin (staff key). | **McMaster-Carr**, **SendCutSend** (custom ring), **Local metal fabricator** |
| **Head mount — magnetic** *(candidate, D-4)* | Locating pins plus rated magnets; **needs a keyed retainer as well** (magnets alone won't stop pulling). | **McMaster-Carr**, **K&J Magnetics** |
| **Keyed low-voltage head connector** | Across the mount: switched mic 5 V, USB 2.0 data (no Pi VBUS), speaker pair, LED 5 V + data, head-present loop, spare pair. Keyed, ground first-make/last-break, head-present breaks first. Pogo pins on arc pads (bayonet) or rated magnetic pogo connector (magnetic). | **DigiKey**, **Mouser** (pogo / magnetic connectors) |

**Mount choice (bayonet vs magnetic) is an open owner decision (D-4).**

---

## 3. Barrel Electronics: Compute, Touch Display, Audio, Power

| Component | Suggested Specs & Notes | Where to Buy / Suppliers |
|---|---|---|
| **Raspberry Pi 5 (v1 compute board)** | 8 GB, active cooler, official rechargeable RTC battery (ML-2020), NVMe or power-loss-protected industrial SD, 5 V / 5 A USB-PD supply. Runs the session controller, wake word, intent router and the local NoETL runtime. | **Raspberry Pi approved resellers**, **CanaKit**, **Adafruit**, **DigiKey** |
| **Small touch display (~5–7 in)** | **Camera-free and mic-free** by model; 7 in proposed (owner confirms, D-5). On the barrel front facet for security-code entry, touch-to-talk (proposed), End, Emergency, and answer text. ≥ 0.75 in touch targets; small brass hood for code privacy. | **Raspberry Pi Touch Display 2** (7 in), **Waveshare**, **Adafruit** |
| **Output-only DAC + Class-D amp** | No ADC or line-in (no second capture path); in the barrel so the head stays cool; works outside a session for Emergency guidance. | **Adafruit** (MAX98357A), **HiFiBerry**, **SparkFun** |
| **Mic gate & listening LED parts** | Dead-man load switch on the mic rail (off by default), sensed listening LED by the display. Circuit detail is layer three. | **DigiKey**, **Mouser**, **Adafruit** |
| **Power & safety hardware** | UL-listed UPS (sealed LiFePO4/VRLA if inside) or listed PSU in a steel power bay, DC fuse block (fuse/PTC per rail), single cloth-covered UL cord with cord grip, strain reliefs, filtered vents, tray temperature sensor. | **McMaster-Carr**, **DigiKey**, **Mouser**, **APC/CyberPower** (UPS), **Amazon** (cloth UL cords) |

---

## 4. Software Stack (NoETL Playbooks + Local Voice on the Pi 5)

All orchestration is **NoETL playbooks** (`playbooks/concierge/`) and subscriptions, verified with `noetl run --runtime local`.

| Layer | Suggested Options | Notes |
|---|---|---|
| **Voice greeting & ranch info** | NoETL playbooks `horsehead_session` (greeting after the disclosure) and `horsehead_turn` (emergency check, intent router, ranch/Mount Shasta FAQ from the Pi cache, answer); `staff_ping`, `horsehead_kb_sync` on the edge | Reuses the spec 013 knowledge base; no lock/valve/actuation tools. |
| **Wake word & intent router** | **openWakeWord**; local router step in `horsehead_turn` on the **Pi 5** | Runs only in a session; emergencies decided locally, never waiting on the cloud. |
| **STT / TTS** | **whisper.cpp** / **faster-whisper**; **Piper** | Local, works when the internet is down. |
| **Speaker diarization** | Local diarization on the Pi 5, addressed turns only | RAM only, deleted at session end; optional opt-in voice binding (D-2). |
| **Cloud personality model** | **Grok API (xAI) only**, personality defined by a versioned **system prompt**; no tools, redacted text only (pending D-1) | Key only via `gsm://<GCP_PROJECT>/iot-grok-api-key` (alias `grok_api`); tests use `grok_api_mock`. |

---

## 5. Front-Desk Screen (Brief — Keep in v1? D-15)

Separate camera-free, mic-free display (10–13 in matte panel, warm wood frame with aged brass trim) for general ranch/Mount Shasta info and a "Ping staff" button only — no codes, sessions, ID reader or payment reader. Own UL-listed power and network. Suppliers: **Waveshare**, **Adafruit**, **Local woodworker**.

---

## 6. Deferred (Future Phase)

Not part of v1 — do not buy:
- **ID scanner** and **contactless payment terminal**, plus their barrel bezels and brackets. If payment is revived it needs a **PCI-validated P2PE terminal** with its own link to the processor and **no raw card data** (PAN/CVV) on the Pi or in NoETL. Each needs its own spec change and owner approval.
- Roaming concierge: ruled out for v1 and Phase 2 (would need its own spec and safety sign-off).

## 7. Phase 2 Note (Not in v1)

**Headless room nodes** sharing the same playbooks (session, turn, staff ping). Room nodes **with microphones conflict with Constitution Principle III** (no audio in guest rooms/bathrooms) and are blocked unless the owner resolves it via a constitution amendment (D-12); button-only, mic-free nodes are not blocked.

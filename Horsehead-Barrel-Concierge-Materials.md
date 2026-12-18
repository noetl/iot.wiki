# Horsehead Barrel Concierge — Materials & Components List

Bill of materials and sourcing guide for the **Mount Shasta Ranch B&B Horsehead Barrel Concierge** (see spec draft: `specs/002-horsehead-barrel-concierge/spec.md` in [noetl/iot](https://github.com/noetl/iot)).

> **Privacy & Safety Rules (Non-Negotiable):**
> - **NO cameras on the horse head** — ever. Eyes are simple warm-amber/white diffuse LEDs only.
> - **Front-desk screen stays strictly camera-free** — general ranch/Mount Shasta info and staff pings only (no camera, no ID scanner, no payment reader).
> - **No raw card data (PAN/CVV)** on local compute or NoETL playbooks — use a PCI-validated P2PE tokenized contactless payment terminal only.
> - **Public recording disclosure plaque** is required on or beside the barrel before any live voice/check-in recording (California two-party consent / CIPA compliance).
> - **Owner approval required** before purchasing hardware or deploying to the ranch network.

---

## 1. Horsehead Barrel Enclosure & 1920s Found-Object Aesthetic

| Component | Suggested Specs & Notes | Where to Buy / Suppliers |
|---|---|---|
| **Cylindrical horse head sculpture / carve** | Minimalist, garage-assembled found-object cylinder (~8–10 in diameter, ~12–14 in long) with simple stylized eye cutouts and slit mouth — not realistic, not scary, not human-like. Turned solid wood blank, hollow wooden cylinder, or custom woodcarving. | **Local Siskiyou/Mount Shasta woodworker**, **Etsy** (custom woodcarving / turned hardwood blanks), **Woodcraft**, **Rockler** |
| **Wooden oak barrel** | Reclaimed full-size or half-size charred oak whiskey/wine barrel (~35 in tall for full barrel so check-in slots sit at comfortable standing height). Hollowed/hinged rear service door for compute board, wiring, and ventilation. | **Oak Barrels Ltd**, **Napa Valley Barrel Co. / California Wine Barrel suppliers**, **Midwest Barrel Co.**, **Local ranch/winery surplus**, **Home Depot / Lowe's** (barrel planters for prototypes) |
| **Aged brass bands, straps & rivets** | 1/2 in – 1 in flat brass bar stock or thin brass strapping, brass round-head rivets, wood screws, and antique brass patina solution (e.g., Jax Brass Darkener) to match 1920s ranch aesthetic. | **McMaster-Carr** (brass bar/shim stock, rivets, fasteners), **OnlineMetals**, **Ace Hardware**, **Amazon** (patina solutions) |
| **Patinated copper ears & trim** | 20–24 gauge copper sheet cut and formed into simple riveted ear tabs + optional verdigris/aged patina finish. | **McMaster-Carr** (copper sheet), **OnlineMetals**, **Rio Grande**, **Local metal shop** |
| **Engraved brass/wood public recording disclosure plaque** | Permanently mounted at eye level on or immediately beside the barrel. Clearly states in legible lettering that lobby voice conversations and self-check-in interactions at the station are recorded (California two-party consent / CIPA notice). | **Etsy** (custom engraved solid brass plaques), **Local trophy / engraving shop**, **PlaqueMaker**, **McMaster-Carr** (blank brass plates for local engraving) |

---

## 2. Eyes, Audio & Compute (Inside Horse Head & Barrel — Camera-Free)

| Component | Suggested Specs & Notes | Where to Buy / Suppliers |
|---|---|---|
| **Simple LED eyes (NO CAMERAS)** | Pair of warm amber or warm white diffused 5mm/10mm LEDs or small NeoPixel/WS2812B warm-amber jewel rings behind frosted glass/acrylic diffusers for subtle listening/speaking glow. Zero camera modules or lenses. | **Adafruit** (diffused LEDs, NeoPixel Jewel, frosted acrylic), **SparkFun**, **DigiKey**, **Mouser** |
| **Far-field microphone array** | USB or I2S far-field mic array with hardware AEC (acoustic echo cancellation) and beamforming so guests can speak naturally in a lobby. Example: **Seeed Studio ReSpeaker USB Mic Array v2.0** or **ReSpeaker 4-Mic Array**. | **Seeed Studio**, **DigiKey**, **Mouser**, **Adafruit**, **Amazon** |
| **Speaker & small amplifier** | Compact 4 Ω / 8 Ω full-range speaker (3–5 W) mounted behind the mouth slit + small Class-D audio amp (e.g., MAX98357A I2S amp or PAM8302 / USB audio DAC + mini amp). | **Adafruit**, **SparkFun**, **Parts Express**, **DigiKey**, **Mouser** |
| **Small compute board** | Local edge compute mounted inside the ventilated barrel with UL-listed power supply: **Raspberry Pi 5 (8 GB)** (arm64, matches NVIDIA DGX Spark arm64 builds) or **NVIDIA Jetson Orin Nano** (for faster local STT/TTS) or a compact **x86_64 mini-PC** (matches MS-A2 amd64 builds). | **Adafruit**, **Seeed Studio**, **SparkFun**, **DigiKey**, **Mouser**, **Amazon**, **CanaKit** |
| **Power & safety hardware** | UL-listed low-voltage DC power supply, surge-protected internal power strip, braided cloth-covered 1920s-style external power cord, strain-relief grommets, and passive/quiet ventilation louvers inside the barrel. | **McMaster-Carr** (grommets, louvers, wire management), **DigiKey**, **Mouser**, **Amazon** (cloth-covered UL cords) |

---

## 3. Barrel-Mounted Check-In & Payment Modules (Complete Guest Journey)

> **Owner Approval Required:** Both ID scanning (PII retention/CCPA/CPRA) and payment terminal setup (PCI-DSS / P2PE scope & merchant account) are gated on owner approval before purchase or live use.

| Component | Suggested Specs & Notes | Where to Buy / Suppliers |
|---|---|---|
| **Built-in ID scanner slot / reader** | Dedicated document reader mounted into a recessed bezel in the wooden barrel for self-check-in. **DRAFT hardware choice:** either a **2D PDF417 barcode + optical ID card slot** (driver's licenses) or a **compact passport MRZ + ID optical tray/flatbed reader** (supports both passport booklets and driver's licenses; e.g., **Thales/Gemalto QS1000 / CR100M**, **DESKO PENTA / ICON**, or **Honeywell / Zebra 2D PDF417 kiosk scanner**). Configured for minimal field extraction with zero raw ID image retention by default. | **POSGuys**, **BarcodesInc**, **CDW**, **DigiKey / Mouser** (OEM scan engines), **Thales / DESKO authorized resellers** |
| **Contactless credit card tap reader (NFC/EMV)** | PCI-validated, P2PE (Point-to-Point Encryption) contactless NFC/EMV payment terminal built into the barrel alongside the ID scanner for check-in balances & incidentals. **DRAFT examples (verify current PCI SSC P2PE listing before purchase):** **Stripe Terminal BBPOS WisePOS E / Reader S700 / Reader M2**, or **Square Reader for Contactless and Chip** (or other PCI P2PE-listed terminal). Only opaque payment intent/reference tokens touch local compute or NoETL playbooks — zero raw PAN/cardholder data. | **Stripe** (Stripe Terminal hardware store), **Square** (Square Shop), **POSGuys**, **CDW** |
| **Barrel flush-mount bezels & brackets** | Custom wood/brass trim bezels and internal aluminum/steel L-brackets to recess the ID reader and contactless tap pad cleanly into the curved oak barrel staves without exposed fasteners. | **McMaster-Carr** (brackets, brass trim, fasteners), **SendCutSend** (custom laser-cut brass/aluminum bezels), **Local woodworker** |

---

## 4. Local-First Voice Assistant & NoETL Orchestration Stack (Software)

All runtime workflows and device integrations are implemented as **NoETL playbooks** (`playbooks/`) and subscriptions (`subscriptions/`), verified locally with `noetl run --runtime local` — not a standalone Python daemon.

| Layer | Suggested Local-First Open-Source Options | Notes |
|---|---|---|
| **Wake word** | **openWakeWord** (e.g., custom ranch wake phrase) | Pre-wake audio buffered in volatile RAM only; never written to disk or transmitted. |
| **Speech-to-Text (STT)** | **whisper.cpp** or **faster-whisper** (local on Pi 5 / Jetson Orin Nano / ranch edge box) | Keeps lobby audio local-first; works when internet is down. |
| **Text-to-Speech (TTS)** | **Piper TTS** or **Kokoro TTS** (local neural voices) | Low-latency warm voice without cloud dependency. |
| **Orchestration & State** | **NoETL playbooks** (`noetl run --runtime local`), NATS JetStream, Home Assistant, Postgres, EHDB | Integrates with `specs/001-device-inventory-topology`, `specs/011-guest-self-registration`, and `specs/013-concierge-robot`. Secrets via `gsm://<GCP_PROJECT>/<secret>` only. |

---

## 5. Front-Desk Screen (Separate Station — Strictly Camera-Free)

The front-desk screen handles **general ranch & Mount Shasta info, check-in overview, and staff pings ONLY** — no camera, no microphone, no ID scanner, and no payment reader.

| Component | Suggested Specs & Notes | Where to Buy / Suppliers |
|---|---|---|
| **Muted / paper-like display** | 10–13 in matte IPS touchscreen or e-ink / low-glare display (no built-in webcam; if a commercial tablet is used, physically select a camera-less industrial/kiosk display panel). | **Waveshare** (matte HDMI/touch panels), **Adafruit**, **DigiKey**, **Mouser**, **E-Ink / Boox / industrial kiosk display suppliers** |
| **1920s wood frame & aged brass trim** | Simple handcrafted warm wood countertop stand or wall frame with aged brass corner brackets to match the barrel station. | **Local woodworker**, **Etsy**, **McMaster-Carr** (brass corner brackets) |

---

## 6. Optional Phase 2 — Roaming Concierge (Deferred Pending Owner Approval)

Not purchased in Phase 1. Tracked for future planning only after Phase 1 is proven and safety/fire-egress sign-off is granted:
- Compact knee-high slow-wheeled differential-drive base (camera-free, warm wood & aged brass shell, cliff/obstacle sensors, UL-listed battery pack)
- Wheeled stair-assist rail with fail-safe power-loss brake and egress-clear parking
- Two UL-listed battery-swap charging docks (stair base and top landing, thermal cutoff, non-combustible clearance)
- Suppliers (future): **McMaster-Carr** (rails, rollers, linear hardware), **SparkFun / Pololu / RobotShop** (low-speed motors, encoders, cliff sensors, LiFePO4 battery management), **Local metal fabricator**.

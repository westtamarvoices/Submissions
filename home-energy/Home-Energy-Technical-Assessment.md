---
title: "Home Energy: Independent Technical Assessment and Handover"
subtitle: "Energizer Homepower HP-6M, 6.64 kW solar, Volvo XC60 T8 Recharge, Tasmania"
date: "6 December 2026"
---

# Home Energy: independent technical assessment and handover

**Prepared:** 6 December 2026 · **Scope:** deliverables 1 to 12 of the handover brief · **Status:** desk research only, nothing tested on the equipment

## How to read this report

Every material finding carries one of these labels:

| Label | Meaning |
|---|---|
| **Verified** | Confirmed in a primary or official source that I could read, or in source code I inspected. |
| **Probable** | Consistent across more than one secondary source, or stated in a credible source I could only see summarised. |
| **Unverified** | Claimed somewhere, but I could not confirm it. |
| **Unsupported** | No evidence found, or the evidence points the other way. |
| **Physical test** | Can only be settled at your house, on your unit. |
| **Professional** | Needs a licensed electrician, your installer or another qualified person. |

**Research limitations.** This session's network reached GitHub directly. It could not reach the Energizer, Enertek, Aurora, TasNetworks, BoM, Open-Meteo, Clean Energy Council, ASIC, SolarQuotes or manual-hosting websites. For those sources I relied on search-engine extracts and did not read the full documents. Claims drawn from them are marked **Probable** at most, even where the extract quoted the document. The two OpenHomepower repositories were cloned and their source code read directly. I did not run that code or connect to any device.

---

## 1. Executive summary: is independent communication possible?

**Short answer: probably yes for read-only monitoring, through an undocumented route. There is no documented open interface.**

1. **The manufacturer's ecosystem appears to have collapsed.** A community project reports that Enertek's domain (`enertek.com.au`) expired in October 2026 and its MQTT broker stopped answering, so the app and portal no longer work for anyone ([openhomepower-hass README](https://github.com/seanlewis/openhomepower-hass)). This is a single, unofficial source. It is consistent with the Clean Energy Council's 2025 action against the product ([SolarQuotes, 2025](https://www.solarquotes.com.au/blog/energizer-homepower-cec-mb3133/)) and with reports that the app was pulled. **Status: Probable. Confirm with the at-home DNS test in section 11.**
2. **The battery should keep operating without the cloud.** The same project says the unit keeps running on its last stored mode, reserve and schedule. **Status: Probable. Your own unit's behaviour is a physical test.**
3. **No documented local API was found.** I found no published Modbus TCP map, no local REST API, no documented MQTT interface and no official register list. The RS485 and CAN ports in the installation manual are described as links to the inverter and between battery modules. They are internal equipment buses, not owner interfaces ([installation manual](https://static1.squarespace.com/static/63d304418862e11aa8e46c62/t/64a6a6b54d00995e9f15cf00/1688643294751/22+11+11+Portal+Energizer-Homepower-Installation-Manual.pdf), via search extract). **Status: Unsupported as a third-party interface.**
4. **A working community route exists, but it is undocumented and reverse-engineered.** OpenHomepower (MIT licence, one author, first commit July 2026, last commit 30 October 2026) logs in to the battery's Wi-Fi gateway over SSH. It then reads a log file that the vendor's own daemon writes each time it polls the battery. The gateway is a "weclouds wegw7628" board running OpenWrt 19.07, which has had no security updates since April 2022 ([OpenWrt 19.07.10 notes](https://openwrt.org/releases/19.07/notes-19.07.10)). The read path sends nothing to the battery. **Status: Verified (code inspected) that the method works as described. Physical test whether your HP-6M (single module) behaves the same way as the author's two-module "HP6".**
5. **Control is possible only through further undocumented steps.** The community project writes registers by publishing reverse-engineered frames to an MQTT broker. Since the cloud closed, that means redirecting the gateway to a local broker by editing its firewall and hosts file. Your brief says not to send undocumented write commands. **Recommendation: do not enable control at this stage.** Stage 7 below sets out what would have to be true before reconsidering.
6. **The money at stake is modest, so the build should be cheap.** On Aurora's Tariff 93 (2026–27), shifting a full battery from off-peak to peak saves at most about 18 c/kWh before battery wear. That is roughly **$1 a day, or $250 to $350 a year**, and probably less (section 9). This argues strongly for an existing platform (Home Assistant) on low-cost hardware, not a bespoke application stack.

**Recommendation:** proceed to Stage 2 (establish communications) with read-only tests at home. If they succeed, build on Home Assistant with the community integration in monitoring mode only, plus an independent, documented energy meter or the solar inverter's own local API as a second source of truth. Defer custom application development and all control until monitoring has run reliably for at least a season.

---

## 2. Equipment specifications check

The owner's and installation manuals could not be opened in this session. The figures below come from search extracts of those manuals and from the community register map.

| Specification (your brief) | Finding | Status |
|---|---|---|
| Manufacturer Enertek Holdings Pty Ltd | App Store listing names Enertek Holdings Pty Ltd as developer ([AppAdvice](https://appadvice.com/app/energizer-homepower/1522272436)). The brand is licensed: 8 Star Energy holds the Energizer licence for home batteries in Australia ([pv magazine, 2022](https://www.pv-magazine-australia.com/2022/05/31/melbourne-based-8-star-energy-set-to-shine-in-europe/)). The warranty document names Entel as warrantor ([warranty PDF](https://saegroup.com.au/wp-content/uploads/energizer-homepower-warranty-document.pdf)). | Probable. Three companies are involved, so it matters which one holds warranty obligations. |
| Manufactured 15 June 2021 | Not checkable remotely. | Physical test (nameplate) |
| 6.14 kWh nominal | Matches extracts of the manual and a reseller spec sheet ([Your Energy Answers](https://yourenergyanswers.com/product/energizer-hp-6m/)). | Probable |
| ~5.83 kWh usable (about 95% depth of discharge) | Not found in any extract. | Unverified |
| LiFePO4, 51.2 V nominal | Matches extracts ([pv magazine launch](https://www.pv-magazine-australia.com/press-releases/new-energizer-homepower-to-disrupt-solar-battery-market/)). The community map records pack voltage from 50.3 V (near empty) to 54.2 V (full), which is consistent with a 16-cell LFP pack. | Probable |
| 120 Ah | 51.2 V × 120 Ah = 6.14 kWh, so it is arithmetically consistent, but I did not find it in a source I could read. | Unverified |
| 71 A max charge/discharge | Not found in any extract. 71 A × 51.2 V ≈ 3.6 kW matches the inverter rating, so it is plausible. | Unverified |
| 3.6 kW inverter | "AC-coupled", 3.6 kW, backup "not exceeding 3.6 kW/16 A" via a UPS function (installation manual extract). The community data recorded 3,520 W discharge. | Probable |
| Round-trip efficiency | 94% maximum (manual extract). The community data shows DC/AC ratios of about 0.972 (charge) and 1.028 (discharge), about 94.5% round trip at the AC terminals. | Probable |
| AC-coupled | Stated in launch coverage. **This means your 6.64 kW array has its own separate solar inverter.** | Probable. Its model is a key unknown (section 10). |
| Interfaces | See section 3. | Mixed |
| Warranty | 10 years. The **full term is conditional on commissioning with the Installer App and staying connected to the Energizer Homepower Cloud** (owner's manual and warranty extracts). One review reports 80% capacity at 10 years. | Probable. That condition can no longer be met if the cloud has closed (section 7). |

---

## 3. Communications capabilities (deliverable 2)

### 3.1 Interface by interface

| Interface | Physically present? | Actual purpose | Usable for third-party monitoring or control? |
|---|---|---|---|
| **2.4 GHz Wi-Fi** | Probable (manual extract). Verified in the community README: "2.4 GHz only". | Gateway uplink to the vendor cloud. Also a web sign-on page on port 80 and SSH on TCP 34522 with published default credentials. | **Monitoring: Probable**, via the community SSH log method. **Control: undocumented.** |
| **Ethernet** | Probable (manual lists it). | Presumably an alternative gateway uplink. | Unverified. Physical test whether the gateway answers the same way over Ethernet. |
| **4G/cellular** | Probable (manual lists "cellular"). | Presumably a cloud uplink where there is no home network. | **Unsupported** as an owner interface. With the cloud gone it has no evident purpose. |
| **Bluetooth** | Unverified. Not in the extracts I saw. | Possibly commissioning. | Unsupported |
| **RS485** | Probable. Listed as "RS 485, CAN 2.0 (To Inverter)". | Inverter command link. The manual says the inverter takes "MODBUS command input". | **Unsupported.** It is an internal control bus. Tapping it could collide with the gateway's polling. **Do not connect to it.** |
| **CAN bus** | Probable. "CAN to the battery" and HP-6M to HP-6S over Cat5e/6. | BMS and module communications. | **Unsupported. Never connect.** It carries battery management traffic. |
| **Modbus TCP** | No evidence. | n/a | Unsupported |
| **Modbus RTU** | Probable that a Modbus-like protocol is used *internally*. The community parser uses function code 0x04 and CRC-16/MODBUS, with a non-standard 10-byte device serial in the frame header. | The gateway polling the inverter/BMS. | Not exposed to owners. Undocumented, non-standard framing. |
| **Local REST API** | No evidence beyond the sign-on web page. | Gateway configuration (Wi-Fi). | Unsupported |
| **MQTT** | Verified in code: the gateway is an MQTT client of `in.tm.enertek.com.au` on port 1884, **plaintext, no TLS**, with credentials fixed in firmware. | Telemetry to, and commands from, the vendor cloud. | Only by redirecting the gateway to your own broker, which changes the vendor configuration. |
| **WebSocket** | No evidence. | n/a | Unsupported |
| **Demand response (DRED/DRM)** | Unverified for the HP-6M. | AS/NZS 4777 demand response modes are network-operator functions. | Your brief is correct: demand response terminals are not a general battery management interface. |
| **Cloud API** | The app used one. | Vendor portal and app. | Reported closed since October 2026. Probable. |

### 3.2 What the community project actually reads

These findings come from code I inspected: `registers.yaml`, `protocol.py`, `transport.py` and `control.py` in [openhomepower-hass](https://github.com/seanlewis/openhomepower-hass).

- **Method:** SSH to the gateway, then run `grep … /tmp/wemonitor.log | tail`. The log sits in RAM (`/tmp`), so it is lost when the gateway reboots, and it depends on the closed-source vendor daemon continuing to write it.
- **Fields rated "confirmed"** (checked against the vendor portal or physics): state of charge, pack voltage, AC and DC charge and discharge power, solar power, grid import and export, AC voltage, frequency, daily energy counters, operating mode, device clock and serial.
- **Fields rated "candidate"** (plausible, not verified): battery health (register 88, which "reads 100", so it is not useful as a degradation measure), two temperatures (naming inferred from thermal behaviour, "absolute calibration is unverified"), per-module currents, and backup load.
- **Not available at all:** cycle count, cell voltages, BMS alarms and fault codes, BMS-reported capacity, and charge/discharge current limits.
- **Security observation:** the SSH connection is made with host-key checking disabled (`known_hosts=None`). An attacker on the same network segment could impersonate the gateway. This is acceptable only on an isolated network segment (section 6).
- **Write path (not recommended now):** an allowlist of registers observed being written by the vendor app: max SOC (67), on-grid reserve (105), reserve block (120–123), schedule block (126–230), mode (231). This shows a careful approach, but these are still **undocumented write commands** to a lithium battery. Responsibility for any fault would rest with you.

### 3.3 Answers to the specific questions in section 5 of the brief

- **Official register map:** none found. **Unsupported.**
- **OEM or shared hardware:** the gateway is identified as a "weclouds wegw7628". I found no evidence of which company built the inverter/BMS, or of a re-badged sibling with documentation. **Unverified.** A nameplate photograph and the inverter's internal model number (installer documentation) could resolve this.
- **Home Assistant integrations:** only OpenHomepower. It is new (July 2026), has a single author and 2 stars, and its maturity is limited. **Verified.**
- **[OpenAmpere](https://github.com/Gr33ndev/OpenAmpere) and [house-battery-manager](https://github.com/albatorsk/house-battery-manager):** this session's scope did not allow me to inspect them, and I found nothing in searches connecting either to the Homepower. **Unverified. Do not assume compatibility.**
- **Firmware updates and security support:** none. The community project states "Firmware updates and support from Enertek: None". The gateway OS has been end of life since April 2022. **Probable.**

---

## 4. Manufacturer and cloud service status (deliverable 3)

| Question | Finding | Status |
|---|---|---|
| App removed from App Store on 15 Feb 2025 and Google Play on 30 Jan 2025 | I could not confirm either date. AppAdvice's cached listing shows a last update of 11 August 2022. A SolarQuotes reader reported on 17 July 2025 that the app was "no longer in the App store". | Removal: Probable. Exact dates: Unverified. |
| Cloud still operating | The community project reports the domain expired and the broker stopped answering in October 2026. | Probable (single source). Physical test (section 11, step 5). |
| Clean Energy Council action | In March 2025 the CEC said it intended to suspend Homepower listings from 14 March 2025. Reasons: the importer was not registered as an EESS Responsible Supplier, and Enertek did not cooperate with an investigation ([SolarQuotes](https://www.solarquotes.com.au/blog/energizer-homepower-cec-mb3133/)). A 2023 CEC list shows HP-6M approvals expiring 2 May 2025 ([CEC PDF](https://assets.cleanenergycouncil.org.au/documents/products/CEC-Approved-Batteries-2023-12-21.pdf)). | Probable |
| Company status of Enertek Holdings | No public notice of administration or liquidation found. Not checked against ASIC. | Unverified. Run a free ASIC Connect search (section 11). |
| Has another company taken responsibility? | No evidence. One New Zealand installer reported batteries "abandoned by Enertek" that Enertek, Energizer and the installer all declined to collect (SolarQuotes comments, April 2025). | Unsupported |
| Customer support | Warranty claims go through the authorised reseller that sold the product. The Australian Consumer Law guarantees apply in addition. | Probable |
| Alternative apps | No official replacement. An App Store app named "HomePower" (Xiamen Sossen Energy) is unrelated. | Probable |
| Product recalls | No recall found for Energizer Homepower on the searchable Product Safety Australia results. Recalls found were for other Energizer-branded products. | Probable that no recall exists. Confirm with a direct search of [productsafety.gov.au](https://www.productsafety.gov.au/). |

---

## 5. Recommended architecture (deliverable 4)

### 5.1 Challenging the proposed architecture

ChatGPT proposed: iPhone → Home Assistant or independent server → "supported communications interface" → HP-6M. The shape is right. Three assumptions need correcting:

1. **There is no "supported" interface.** The only proven path is an undocumented SSH log read. The architecture must treat the battery as an **unreliable, untrusted, read-mostly data source**.
2. **Building an independent FastAPI server, database and PWA duplicates Home Assistant.** Home Assistant already provides history, long-term statistics, an energy dashboard, notifications, an iOS app, user accounts and MFA. For one household, one maintainer and about $300 a year of savings, a bespoke stack is a maintenance liability.
3. **The battery should not be the only meter.** If its gateway dies (2021 hardware on an unsupported OS), you lose all visibility. Add an independent, documented measurement source.

### 5.2 Recommended design

```
iPhone (Home Assistant Companion app, Face ID on the device)
   │  WireGuard VPN only: no open ports (WireGuard on router, or Tailscale)
   ▼
Home Assistant OS on dedicated low-power hardware (Trusted LAN or Server VLAN)
   ├─ OpenHomepower integration: SSH log source, CONTROL DISABLED, pinned to a reviewed commit
   ├─ Solar inverter's own local integration (if your model has a documented one)
   ├─ Independent energy meter with CT clamps (documented local API)
   ├─ Open-Meteo Solar Forecast or Forecast.Solar (forecast only)
   ├─ Tariff as configuration (helpers/YAML), not code
   ├─ Recorder (SQLite) plus nightly encrypted off-device backups
   └─ Decision engine as a small, separately tested Python package (AppDaemon or a custom
      integration) that produces RECOMMENDATIONS with written explanations
        │
        ▼  firewall: only the HA host may reach the battery on TCP 80 and 34522
IoT VLAN: Homepower gateway (no internet access needed now the cloud is gone)
```

### 5.3 Component decisions

| Decision | Recommendation | Why |
|---|---|---|
| Platform | **Home Assistant OS** | The only platform with an existing Homepower integration. Mature energy features, and the Companion iOS app supports local and VPN access. |
| Hardware | **Home Assistant Green** or **Raspberry Pi 5 with an SSD**. An Intel N100 mini PC if you also want Docker workloads. | Low power (5–10 W), supported, cheap. Avoid SD cards for the database. |
| Database | Built-in recorder (SQLite) for now. Add InfluxDB only if you need multi-year high-resolution queries. | Keep it simple. Long-term statistics are retained indefinitely by default. |
| Custom backend | **Not yet.** Write the decision engine as a library with unit tests, run inside AppDaemon or as a custom integration. | Testable against simulated data (Stage 6) without a separate server. |
| iPhone | **Home Assistant Companion app.** No native app or PWA for now. | Free, maintained, supports notifications and widgets. |
| Remote access | **WireGuard** (on the router if supported) or **Tailscale** (free personal plan). No port forwarding. Nabu Casa is optional. | Avoids an internet-facing login page. |
| Docker | Only on a mini PC, and only if needed. | HA OS manages its own add-ons. |
| Second data source | **Highly recommended**: your solar inverter's local API if it has one, and/or a CT-clamp meter installed by an electrician. | Independent validation of battery readings, and continuity if the gateway fails. |

### 5.4 Is the existing prototype still useful?

At most as a **design reference** for screens and explanations (section 5A). It should not become the production app: browser local storage is not durable, there is no authentication model, and the data is simulated.

---

## 5A. Prototype review (deliverable 5)

**Basis:** the prototype's on-screen text, supplied on 6 December 2026. The HTML source has **not** been seen, so code quality, security, storage handling and accessibility are still unreviewed. This review covers the calculations, assumptions and content.

### 5A.1 What it does well

- The "SIMULATION ONLY — no equipment connected. No commands are sent." banner is honest. Keep this wording standard throughout the real application whenever a value is not measured.
- It labels its own limits: example rates, a manually entered forecast, savings that exclude fixed charges and battery wear, and alerts that appear on screen only.
- It needs no cloud account and can export CSV.
- Measured usable capacity is optional, not assumed.

### 5A.2 Calculation and assumption problems

| # | Issue | Effect | Fix |
|---|---|---|---|
| 1 | **Savings assume every avoided import would have been billed at peak.** | Overstates savings. On Tariff 93, weekends, overnight and weekdays 10 am–4 pm are off-peak (17.02 c, not 36.19 c). | Value each avoided kWh at the rate for its half-hour. Daily totals cannot do this: the log needs peak and off-peak columns, or interval data from Home Assistant. |
| 2 | **No allowance for forgone feed-in.** Solar stored in the battery would otherwise have earned 9.276 c/kWh. | Overstates savings. | Subtract (solar charged into the battery × feed-in tariff). |
| 3 | **Round-trip efficiency is an input but not visibly applied to the savings log.** | kWh charged ≠ kWh delivered. | Either log both charged and discharged kWh, or apply the efficiency once, consistently. |
| 4 | **Grid charging is logged, but how it is costed is unclear.** | Possible double counting or omission. | Subtract grid-charging kWh × the rate when it occurred (normally off-peak). |
| 5 | **Exports are logged alongside battery savings.** | Export income is solar income, not a battery saving. Mixing them inflates "savings". | Report solar savings and battery savings separately. |
| 6 | **"6.14 kWh battery" in the header.** | That is nominal capacity. Usable capacity is unverified, and a 2021 pack will have degraded. | Show "6.14 kWh nominal" and a separate "estimated usable" figure, labelled as an estimate. |
| 7 | **Charge and discharge start times have no time-zone rule.** | Aurora's peak windows are defined in AEST, and the battery's clock ignores daylight saving. Times will be an hour out from October to April. | Store all windows in AEST and display them in local time with a daylight-saving note. |
| 8 | **Vehicle charging demand accepts any kW value.** | AC charging cannot run below about 1.4 kW (6 A single phase). A smaller "surplus" cannot actually be used. | Treat surplus below 1.4 kW as unusable for the car, and cap at the charger's rating. |
| 9 | **"Tariff optimisation" strategy** gives no visible wear or loss check. | May recommend grid charging that loses money once losses and wear are counted. | Show the per-kWh comparison (section 9.2), including a configurable wear cost, beside every recommendation. |
| 10 | **Reserve and target percentages** have no stated limits. | A reserve below the installer's setting, or a target above 100%, could be entered. | Validate: reserve ≥ installer value (once known), target ≤ 100, reserve < target. |
| 11 | **"Potential surplus" = solar − home load** ignores the battery's own charging. | The figure is genuine surplus only when the battery is full or not charging. | Name it "solar minus load", or subtract the battery's charge power. |

### 5A.3 Worked example of problems 1 and 2

A weekday on which the battery delivers 5.5 kWh: 4.0 kWh during the 4–9 pm peak and 1.5 kWh overnight. It was charged with 5.85 kWh of solar (94% round trip).

- **Prototype's method:** 5.5 × 36.19 c = **$1.99**
- **Correct method:** (4.0 × 36.19) + (1.5 × 17.02) − (5.85 × 9.276) = 144.8 + 25.5 − 54.3 = **$1.16**

The prototype overstates that day by about 70%. On a weekend the correct figure falls to about $0.40, against a prototype figure of $1.99.

### 5A.4 Storage and data safety (from the visible text)

Browser local storage is the only store. It is limited in size, can be cleared with the browser's site data, and is not backed up. CSV export exists, but no import is visible. One cleared browser loses the whole log, with no way back from an exported file.

### 5A.5 Verdict

**Retain as a design mock-up and a planning calculator; replace its data and calculation layers.** Its screen structure maps well onto the planned Home Assistant dashboards, and its honest labelling should be carried forward. Fix problems 1 to 5 before trusting any savings figure, and do not extend it into the operational system, which should take measured data from Home Assistant.

### 5A.6 Corrected rebuild (6 December 2026)

Because the source was not supplied, a corrected version was rebuilt from the prototype's screen layout: `home-energy/prototype/index.html`. It is still simulation only, sends no commands and makes no network requests (a Content Security Policy blocks them). It fixes problems 1 to 11:

- The savings log takes peak and off-peak battery output separately. It subtracts the feed-in tariff forgone on stored solar and the cost of grid charging, applies wear, and values weekend "peak" entries at the off-peak rate. Export income is shown separately. The worked example in 5A.3 gives $1.16 (weekday) and $0.39 (weekend).
- Tariff windows are held in AEST and shown in local time on the plan date, including daylight saving.
- The planner shows the per-kWh grid-charging test (peak − off-peak ÷ efficiency − wear) and recommends no grid charging when it fails, on weekends, or in self-consumption mode. Outage preparation shows what charging will cost.
- Validation covers reserve < target, the installer's reserve, value ranges, and evening use within daily use.
- Car charging respects the 1.4 kW minimum and the charger's maximum.
- Capacity is shown as nominal vs estimated usable, and battery health is labelled as an app estimate.
- CSV import is added (merges by date and reports skipped rows), alongside export and copy. Stored data is versioned.

It was tested in Chromium at phone width in light and dark mode: no script errors, worked example reproduced, CSV round-trip, invalid-row rejection and reload persistence. Settings and the log are still saved in one browser only, so regular CSV export remains essential.

**Still to do:** compare against the original source, if it is supplied, for any features the screen text did not show.

---

## 6. Cybersecurity threat model (deliverable 6)

### 6.1 Assets and trust boundaries

Assets: the battery's settings (reserve, schedule, mode), household telemetry (it reveals occupancy patterns), Home Assistant credentials, the VPN keys, and the Volvo account token.

Boundaries: internet ↔ router; Trusted LAN ↔ IoT VLAN; Home Assistant ↔ gateway; phone ↔ VPN.

### 6.2 Threats and controls

| Threat | Impact | Controls |
|---|---|---|
| **Compromised gateway** (end-of-life OpenWrt, default password `123456`, plaintext MQTT) | An attacker on your network could alter the schedule or reserve, or pivot to other devices. | Put the gateway on an **IoT VLAN with no internet access** and no inbound access except from the Home Assistant host on TCP 80 and 34522. Consider changing the gateway password once monitoring works (record it in a password manager). Never forward its ports. |
| **Gateway impersonation** (SSH host key not checked) | False readings fed to Home Assistant, for example a fake full battery. | VLAN isolation, a DHCP reservation, and plausibility checks in the decision engine (SOC changes must match the measured power). Ask the integration author to pin host keys. |
| **Compromised router** | All local controls bypassed. | Current firmware, admin interface on LAN only, strong unique password, UPnP disabled, no remote admin. |
| **Compromised Home Assistant server** | Full control path, if control is ever enabled. | Keep **control disabled** (no write path exists in read-only mode). Separate admin and everyday accounts. MFA (TOTP). Automatic backups. Updates applied promptly but not on day one for the community integration. |
| **Malicious or compromised update** (HACS integration, single maintainer) | Code execution on HA, and possibly battery writes. | **Pin OpenHomepower to a reviewed commit**, read the diff before upgrading, turn off automatic HACS updates, and watch the repository for ownership changes. |
| **Compromised iPhone** | Session token theft. | Device passcode and Face ID, current iOS, Companion app over VPN only, revoke refresh tokens in HA if the phone is lost. |
| **Manufacturer services** | Cloud gone, so less risk. But anyone who re-registers `enertek.com.au` could receive the gateway's MQTT connection and send commands. | **Block the gateway's internet access.** This is the single most important control, because the gateway trusts that hostname and uses no TLS. |
| **Unauthorised battery control** | Over-discharge below the reserve, or grid charging at peak. | Control off. If ever enabled: allowlisted commands only, range limits inside manufacturer limits, a separate "operator" role, confirmation on the phone, audit log, rate limiting, and an emergency stop (section 7). |
| **Replay attacks** | Re-sending an old schedule. | Not applicable while read-only. The gateway protocol has no replay protection, so isolation is the control. |
| **Volvo account compromise** | Vehicle location and remote functions exposed. | Use official OAuth via the Home Assistant Volvo integration, MFA on your Volvo ID, and grant minimal scopes. |
| **Data loss** | Loss of years of history. | Nightly HA backups, encrypted, copied off the device (NAS or USB), with a restore test twice a year. |

### 6.3 Cryptography and post-quantum readiness

Use established protocols only: WireGuard (Curve25519, ChaCha20-Poly1305), TLS 1.3 for HA when accessed by name, and SSH. Post-quantum readiness comes from keeping these components updated as their maintainers add hybrid post-quantum key exchange; OpenSSH has already made a hybrid post-quantum key exchange its default. Do not add custom or experimental cryptography. The weakest link is the gateway, which cannot do TLS at all. Network isolation is the only available mitigation.

### 6.4 Passkeys and MFA

Home Assistant core offers TOTP MFA ([docs](https://www.home-assistant.io/docs/authentication/multi-factor-auth)). Native passkey login is **not** in core; a 2024 pull request was declined, and passkeys are available only through community add-ons. **Status: Probable.** Recommended combination: VPN plus HA password plus TOTP. Face ID protects the phone and app.

---

## 7. Electrical safety and regulatory assessment (deliverable 7)

| Topic | Assessment | Status |
|---|---|---|
| Battery installation | AS/NZS 5139:2019 (battery system installation safety). AS/NZS 4777.1 (inverter installation). AS/NZS 3000 (Wiring Rules). | Professional. Relevant to any physical change. |
| Inverter grid protection | AS/NZS 4777.2:2020 is mandatory for TasNetworks connections from 18 December 2021 ([TasNetworks requirements](https://www.tasnetworks.com.au/config/getattachment/52bb97ef-b872-4c17-b394-12cbb38ac55a/tasnetworks-basic-micro-eg-connection-technical-requirements-v3-2.pdf)). Your unit was made in June 2021, so its compliance version depends on the installation date. | Professional. Your installer's certificate states it. |
| Grid protection and anti-islanding | Set inside the inverter firmware. Nothing in this project touches them, and nothing exposed by the community project addresses them. | Verified (by absence in code) |
| Export limits | TasNetworks limits apply to solar plus battery export combined. Figures found (5 kW vs 10 kW single-phase) conflict. | Unverified. Check your connection approval. |
| Electrical work | In Tasmania, electrical installation work must be done by a licensed electrician (regulated by Consumer, Building and Occupational Services). This includes CT clamps inside the switchboard and an EV charger circuit. | Professional |
| Opening the enclosure | **Never.** No step in this plan requires it. | n/a |
| Warranty | The full 10-year term required a continuous cloud connection. If the cloud closed, that condition is impossible to meet through no fault of yours. Consumer guarantees under the Australian Consumer Law remain regardless. Using community software, and especially redirecting the gateway or writing settings, could give a warrantor grounds to dispute a claim. | Probable. Seek advice (for example Consumer, Building and Occupational Services) before any claim. |
| CEC listing lapse | Affects eligibility for incentives on new installations. It does not of itself make continued use of an installed unit unlawful. | Probable |
| Federal battery rebate | The Cheaper Home Batteries Program applies to new capacity, not to existing batteries ([CER](https://cer.gov.au/news-and-media/news/2025/december/changes-to-cheaper-home-batteries-program)). It is relevant if you eventually replace or expand. | Probable |

### Safety design rules for the application (non-negotiable)

1. Read-only by default. **No write code path is installed or enabled** until Stage 7 gates are met.
2. Readings older than 2 polling intervals are shown as stale (grey, with age). Decisions are never made on stale data.
3. Plausibility checks: SOC 0–100; SOC changes consistent with measured energy; power within ±3.7 kW AC; on failure, mark "untrusted" and notify.
4. On loss of communication the application does nothing. The battery continues on its own stored settings.
5. If control is ever enabled: allowlisted operations only, values clamped inside manufacturer limits, reserve never set below the installer's value, every command logged (who, what, when, before and after), a kill switch that disables all automations, and a manual-override period during which automation stays off.

---

## 8. Development roadmap (deliverable 8)

| Stage | Exit criteria (gate) | Estimated effort |
|---|---|---|
| **1. Verify equipment** | Nameplate photos; solar inverter model; tariff from your bill; installer certificate; ASIC and CEC checks done. | 1 evening |
| **2. Establish communications** | Sign-on page reached; DNS test done; read-only SSH check confirms `/tmp/wemonitor.log` exists (section 11). | 1–2 hours |
| **3. Read-only monitoring** | Home Assistant running; OpenHomepower in SSH-log mode with control disabled; 14 days of data at >98% availability; readings match the solar inverter or meter within 5%. | 1–2 weekends |
| **4. Secure local storage** | VLAN and firewall in place; VPN working; MFA on; backups copied off the device and a restore tested. | 1 weekend |
| **5. Tariff and weather** | Tariff 93 periods and rates in configuration (AEST-based); forecast integration compared against actual generation for 30 days. | 1 weekend |
| **6. Decision engine (simulated)** | Unit-tested engine; replay of 90 days of your real data; recommendations with written explanations; estimated savings vs actual. | 2–4 weekends |
| **7. Validate control (gate only)** | Proceed **only if**: a manufacturer or OEM register document is obtained, *or* you make an informed, written decision to accept the community write path, with a professional consulted. Plus at least 3 months of stable monitoring. Default: **stop here.** | n/a |
| **8. Controlled charging/discharging** | Only after Stage 7. Begin with one reversible change (the schedule), confirmed by human approval each time. | Deferred |
| **9. Vehicle charging** | Volvo state of charge visible in HA. If wanted, a locally controllable EV charger installed by an electrician. | Optional |
| **10. Security and safety review** | Threat model re-checked; dependency review; restore test; written operating notes. | 1 weekend |

---

## 9. Energy economics and decision engine design

### 9.1 Aurora Tariff 93 (2026–27)

From [Aurora's residential prices page](https://www.auroraenergy.com.au/residential/products/residential-all-prices) and the [Tasmanian Economic Regulator](https://www.economicregulator.tas.gov.au/for-customers/current-regulated-prices), via search extracts (**Probable**; confirm against your bill):

| Item | Rate |
|---|---|
| Peak | 36.1878 c/kWh |
| Off-peak | 17.0200 c/kWh |
| Supply | 172.3469 c/day |
| Feed-in (regulated, from 1 July 2026) | 9.276 c/kWh ([Aurora](https://www.auroraenergy.com.au/residential/payments/tasmanian-energy-prices)) |
| Peak periods | Weekdays 7–10 am and 4–9 pm **AEST**. During daylight saving they become 8–11 am and 5–10 pm local time. Weekends are all off-peak. |

**Design consequence:** store tariff windows in AEST (UTC+10) and convert to local time. The battery's own clock also ignores daylight saving (community code finding), so any schedule written to it is offset by an hour from October to April.

### 9.2 What each kilowatt-hour is worth

Battery round-trip efficiency is taken as 94% (Probable).

| Action | Value per kWh delivered from battery |
|---|---|
| Store solar, use at weekday peak | 36.19 − 9.276/0.94 ≈ **26.3 c** |
| Store solar, use off-peak (overnight, weekends) | 17.02 − 9.276/0.94 ≈ **7.2 c** |
| Grid charge off-peak, use at peak | 36.19 − 17.02/0.94 ≈ **18.1 c** |
| Grid charge off-peak, use off-peak | negative. Never do it. |

**Degradation cost** is the hurdle each action must clear. Formula: *replacement cost ÷ (remaining usable lifetime throughput in kWh)*. As an illustration only: if a replacement would cost $6,000 and the pack has 15 MWh of useful throughput left, wear costs 40 c/kWh. Then **even peak shifting loses money**, and the battery is best kept for solar-to-peak use and backup. Only with a low cost basis (the battery is already paid for and has no resale value) or long remaining life does arbitrage pay. The engine must make this a configurable number and show it in every explanation.

**Ceiling on annual benefit.** About 5.5 kWh a day × weekday peak value × 261 weekdays ≈ **$250–375 a year**, depending on how often solar fills the battery. In winter in northern Tasmania, solar will often not fill it, and grid arbitrage at 18 c minus wear is the only option. This ceiling justifies spending at most a few hundred dollars on hardware.

### 9.3 Decision engine (recommendation mode)

Inputs: SOC (measured), usable capacity (application estimate, labelled as such), solar forecast (P10/P50/P90 where available), household load forecast (from your own history, by weekday and season), tariff schedule, feed-in tariff, efficiency, wear cost, outage reserve, Volvo SOC and departure time.

Method: a 24–48 hour rolling optimisation at 30-minute steps (a small linear program, or a rule set to start with). Objective: minimise grid cost minus export income plus wear cost, subject to reserve ≥ the configured backup floor and battery power within 3.6 kW.

Outputs: plain-English recommendations, for example: "Tonight: no grid charging. Tomorrow's forecast of 18 kWh solar will fill the battery by 1 pm. Expected saving $0.00 from grid charging vs a wear cost of $0.42." Each recommendation carries its inputs, so you can audit it later.

Outage reserve: the HP-6M's backup function supplies essential loads up to 3.6 kW. Raise the reserve recommendation before forecast storms (BoM warnings).

---

## 9A. Vehicle charging (Volvo XC60 T8 Recharge)

- **Monitoring:** Home Assistant has an **official Volvo integration** using Volvo's public APIs. It provides battery state of charge, range and charging status, but **does not start or stop charging** ([home-assistant.io/integrations/volvo](https://www.home-assistant.io/integrations/volvo/)). Plug-in hybrid support depends on Volvo's API coverage for your model and region. **Probable. Physical test with your Volvo ID.**
- **Control:** charging must therefore be controlled at the **charger (EVSE)**. Options with local control: OpenEVSE (local HTTP/MQTT API, solar divert), Sigenergy or other OCPP 1.6J chargers, or myenergi Zappi (its own CT-based solar mode; sources conflict on OCPP and HA support). **Probable.**
- **Physics check:** AC charging normally cannot go below 6 A (≈1.4 kW single phase). With 6.64 kW of solar, genuine surplus above household load is often below that in winter.
- **Economics:** solar surplus charging saves only the gap between off-peak and the feed-in tariff, ≈ **7.7 c/kWh**. The car's 18.8 kWh (gross) battery means roughly $1 per full solar charge. **Simplest option first:** charge in the weekday 10 am–4 pm and overnight off-peak windows using the car's own charging timer. A new EVSE (about $1,500–2,500 installed) does not pay back on this tariff alone.

---

## 10. Indicative costs in AUD (deliverable 9)

Prices are typical late-2026 retail estimates I have **not verified** against current listings. Treat them as order-of-magnitude.

| Item | One-off | Running |
|---|---|---|
| Home Assistant Green, *or* Raspberry Pi 5 (8 GB) with case, official power supply and SSD | $180–$300 | ≈5 W ≈ 44 kWh/yr ≈ **$10–15/yr** |
| N100 mini PC (alternative) | $250–$400 | ≈8–12 W ≈ **$20–30/yr** |
| VLAN-capable router or access point (only if yours cannot do it) | $0–$400 | $0 |
| Independent CT-clamp meter (for example a Shelly Pro EM/3EM), with electrician installation | $150–$250 device + $150–$300 labour | $0 |
| WireGuard / Tailscale personal | $0 | $0 |
| Nabu Casa (optional, not required) | $0 | ≈US$65/yr |
| Open-Meteo / Forecast.Solar (personal, non-commercial) | $0 | $0 |
| Smart EV charger (optional) | $1,500–$2,500 installed | $0 |
| UPS for the HA host and router (optional) | $100–$200 | $0 |

**Recommended minimum:** $200–$350 one-off, $10–15 a year.

---

## 11. Practical next steps at home (deliverable 11)

All of these steps are **read-only**. None of them opens equipment or changes any setting.

1. **Photograph labels:** the battery nameplate (model, serial, manufacture date, ratings), the solar inverter nameplate (make and model), and the switchboard labels. Do not open covers.
2. **Find your paperwork:** the installer's certificate of compliance, the installation date, the solar inverter model, and your Aurora bill (tariff number, rates, feed-in rate).
3. **Check the old app or portal:** does it still load your battery? Note the date of the last data it shows.
4. **Find the battery on your network:** in your router's device list, look for the hostname **Homepower**. Note its IP address and whether it is on Wi-Fi or Ethernet, then create a DHCP reservation for it.
5. **Cloud status test:** on a computer, run `nslookup in.tm.enertek.com.au` and `nslookup enertek.com.au`. "Non-existent domain" for both supports the report that the cloud has closed.
6. **Sign-on page:** from a computer on the same network, open `http://<battery-ip>`. Take a screenshot of the page. **Do not log in to change anything.**
7. **Optional read-only SSH check.** Only if you are comfortable with it. It logs in to the gateway with the published default password, and does not touch the battery itself.
   `ssh -p 34522 homepower@<battery-ip>` (password `123456`), then only:
   `cat /etc/openwrt_release` · `uname -a` · `ls -la /tmp/wemonitor.log` · `tail -3 /tmp/wemonitor.log` · `exit`
   Send me the output with the serial numbers removed. That single result settles Stage 2.
8. **Corporate checks:** search ASIC Connect (free) for Enertek Holdings Pty Ltd and for the warrantor named in your warranty document. Search productsafety.gov.au for "Homepower".
9. **Ask your installer** (in writing) about warranty support, the inverter's AS/NZS 4777.2 version, your export limit, and whether they hold any Homepower technical documents or a register map.
10. **Attach the Home Energy prototype source file** (`index.html` itself, not its on-screen text) so the code-level review can be completed.

---

## 12. Outstanding questions (deliverable 10)

1. Make and model of the solar inverter, and whether it has a documented local API. *This could become your most reliable data source.*
2. Does your HP-6M gateway behave like the community project's unit (same log file, same register layout for a single module)?
3. Is your gateway on Wi-Fi or Ethernet? Does it have an active SIM?
4. Is the cloud definitely closed (DNS test)? Does the battery still run its last schedule correctly?
5. Who holds warranty obligations now (Enertek, Entel, 8 Star Energy, the reseller)? What is the current ASIC status of each?
6. What is your actual tariff (93, or a flat tariff 31/41)? Is there a feed-in cap?
7. What are your installer-set reserve and operating mode?
8. What is your TasNetworks export limit?
9. Which essential circuits does the backup output supply, if any?
10. What is the Volvo's onboard charger rating, and is your Volvo ID supported by the API in Australia?
11. What cost basis should be used for degradation (replacement plans)?

---

## 13. Structured handover to ChatGPT (deliverable 12)

**Context.** Single-owner residential system in Tasmania: Energizer Homepower HP-6M (AC-coupled, 6.14 kWh LFP, 3.6 kW), separate solar inverter (model unknown) on 6.64 kW of panels, Aurora Tariff 93 (to be confirmed), Volvo XC60 T8 Recharge. The owner's priority is local, secure, independent operation.

**Established facts and assessments.**

- No documented local interface exists. RS485 and CAN are internal buses: do not use them. No Modbus TCP, REST or WebSocket interface was found.
- The vendor cloud reportedly closed in October 2026 (single community source; DNS test pending).
- The only known route is [openhomepower-hass](https://github.com/seanlewis/openhomepower-hass) (MIT licence, one author, created July 2026). It reads `/tmp/wemonitor.log` over SSH (port 34522) on a "weclouds wegw7628" gateway running OpenWrt 19.07 (end of life). Its register map rates 22 fields as confirmed and 6 as candidate. State of health is not usable. Cycle count and BMS alarms are unavailable.
- Control exists in that project only via reverse-engineered MQTT writes and redirecting the gateway's broker. **Owner policy: no undocumented writes. Do not propose them.**

**Decisions made.**

- Platform: Home Assistant OS on low-power dedicated hardware, Companion app on iPhone, WireGuard or Tailscale for remote access. No bespoke FastAPI server or PWA for now.
- Battery integration in read-only SSH-log mode, pinned to a reviewed commit, on an isolated IoT VLAN without internet access.
- Add an independent measurement source (solar inverter API and/or CT meter).
- Decision engine in **recommendation-only** mode, as a unit-tested Python library.

**Do not.**

- Invent register addresses, endpoints or commands.
- Treat "candidate" fields as measurements.
- Shift tariff windows for daylight saving incorrectly: Aurora's windows are defined in AEST.
- Recommend opening the enclosure, wiring changes or anything on the CAN or RS485 bus.

**Next tasks for whoever continues.**

1. The prototype has been rebuilt with corrected calculations (section 5A.6). Compare it with the original source if supplied.
2. After the owner's Stage 2 results, write the HA configuration: VLAN rules, the integration config, tariff helpers in AEST, and a stale-data template sensor.
3. Implement the decision engine with tests: a tariff calendar with daylight saving, a value-per-kWh table (section 9.2), a configurable wear cost, a reserve floor, and plain-English explanations.
4. Re-verify specifications against the manuals. They could not be fetched in this session.

---

## Sources

Read directly (code and README):

- [seanlewis/openhomepower-hass](https://github.com/seanlewis/openhomepower-hass): `README.md`, `custom_components/openhomepower/registers.yaml`, `protocol.py`, `transport.py`, `control.py` (latest commit 30 October 2026)
- [seanlewis/openhomepower-broker](https://github.com/seanlewis/openhomepower-broker) (latest commit 29 October 2026)

Seen through search extracts only:

- [Energizer Homepower installation manual (ANZ)](https://static1.squarespace.com/static/63d304418862e11aa8e46c62/t/64a6a6b54d00995e9f15cf00/1688643294751/22+11+11+Portal+Energizer-Homepower-Installation-Manual.pdf)
- [Owner's manual](https://positiveenergy.com.au/wp-content/uploads/2024/06/Energizer_Homepower_User_Manual.pdf)
- [Manuals+ copy](https://manuals.plus/energizer-homepower/hp-6-series-solar-battery-storage-manual)
- [HP-6 warranty document](https://saegroup.com.au/wp-content/uploads/energizer-homepower-warranty-document.pdf)
- [SolarQuotes: Energizer Homepower batteries in CEC's crosshairs](https://www.solarquotes.com.au/blog/energizer-homepower-cec-mb3133/)
- [SolarQuotes review](https://www.solarquotes.com.au/battery-storage/reviews/energizer-review.html)
- [CEC approved batteries, December 2023](https://assets.cleanenergycouncil.org.au/documents/products/CEC-Approved-Batteries-2023-12-21.pdf)
- [AppAdvice listing](https://appadvice.com/app/energizer-homepower/1522272436)
- [pv magazine: 8 Star Energy](https://www.pv-magazine-australia.com/2022/05/31/melbourne-based-8-star-energy-set-to-shine-in-europe/)
- [pv magazine: Homepower launch](https://www.pv-magazine-australia.com/press-releases/new-energizer-homepower-to-disrupt-solar-battery-market/)
- [RenewEconomy: price and distributor](https://reneweconomy.com.au/energizer-names-price-distributor-for-australian-home-battery-offering-38404/)
- [Aurora residential prices](https://www.auroraenergy.com.au/residential/products/residential-all-prices)
- [Aurora: Tasmanian energy prices](https://www.auroraenergy.com.au/residential/payments/tasmanian-energy-prices)
- [Tasmanian Economic Regulator: current regulated prices](https://www.economicregulator.tas.gov.au/for-customers/current-regulated-prices)
- [TasNetworks basic micro EG technical requirements](https://www.tasnetworks.com.au/config/getattachment/52bb97ef-b872-4c17-b394-12cbb38ac55a/tasnetworks-basic-micro-eg-connection-technical-requirements-v3-2.pdf)
- [AER export services report 2025](https://www.aer.gov.au/system/files/2025-12/AER%20-%20Facilitating%20CER%20in%20Australia%E2%80%99s%20two-way%20energy%20system%20-%20Export%20services%20network%20performance%20report%202025.pdf)
- [OpenWrt 19.07.10 release notes](https://openwrt.org/releases/19.07/notes-19.07.10)
- [Home Assistant MFA](https://www.home-assistant.io/docs/authentication/multi-factor-auth)
- [Home Assistant WebAuthn discussion](https://community.home-assistant.io/t/webauthn-authentication-passkeys-security-keys/439166)
- [Home Assistant Volvo integration](https://www.home-assistant.io/integrations/volvo/)
- [ha-volvo-cars (archived)](https://github.com/thomasddn/ha-volvo-cars)
- [Open-Meteo BOM API](https://open-meteo.com/en/docs/bom-api)
- [Open-Meteo terms](https://open-meteo.com/en/terms)
- [BoM data services](https://www.bom.gov.au/resources/data-services)
- [CER: changes to Cheaper Home Batteries Program](https://cer.gov.au/news-and-media/news/2025/december/changes-to-cheaper-home-batteries-program)
- [Gridly: EV charger comparison](https://www.gridly.com.au/blog/best-home-ev-charger-australia-2026/)
- [OpenEVSE listing](https://selorahomes.com/devices/openevse/advanced-series/)
- [ev.care: XC60 T8 charging guide](https://ev.care/en-au/guides/volvo/volvo-xc60-t8-phev/charging-guide)
- [review.solar: CEC listing actions](https://review.solar/findings/cec-listing-actions-expiry-record-2026)
- [Product Safety Australia](https://www.productsafety.gov.au/)

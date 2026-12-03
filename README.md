# Jewellery Store Protection & Theft Detection — Reference

A detailed reference on how jewellery stores are protected, with a strong focus on
**detecting people who try to leave with concealed jewellery**.

> Standards, product classes and laws mentioned here are given as orientation. Always
> confirm current requirements with your insurer, a certified security integrator and a
> local lawyer before buying equipment or writing staff policy.

## The layered model

Jewellery security is built in layers. Each layer has one job:

| Layer | Goal | Examples |
|---|---|---|
| **Deter** | Make the store look like a hard target | Visible cameras, public-view monitors, buzz-in door, signage, greeting every customer |
| **Detect** | Know quickly that something is wrong | Alarms, RFID tags, case sensors, AI video analytics, staff observation |
| **Delay** | Slow the attacker down until help arrives | Smash-resistant glass, safes, mantraps, fog, bollards |
| **Respond** | Get help and preserve evidence | Panic buttons, 24/7 monitoring, police link, off-site video |
| **Recover** | Get stock back and prevent repeats | Item IDs/photos, inscriptions, crime-alert networks, insurance |

No single layer is enough. A thief who defeats one (rips off a tag, hides from a camera)
should be caught by another.

![Layered security model](images/layered-defense.svg)

![Example store floor plan](images/store-floor-plan.svg)

## Files

| # | File | Contents |
|---|---|---|
| 01 | [01-physical-protection.md](01-physical-protection.md) | Glass, display cases, safes, doors, mantraps, shutters, bollards, fog |
| 02 | [02-intrusion-and-holdup-alarms.md](02-intrusion-and-holdup-alarms.md) | After-hours alarms, sensors, grades, signalling, panic/hold-up systems |
| 03 | [03-cctv-video-surveillance.md](03-cctv-video-surveillance.md) | Camera placement, resolution (DORI), recording, retention, evidence |
| 04 | [04-theft-detection-overview.md](04-theft-detection-overview.md) | **How concealed-jewellery theft is detected — the full detection chain** |
| 05 | [05-rfid-eas-item-tagging.md](05-rfid-eas-item-tagging.md) | RFID and EAS tags on jewellery, exit portals, booster-bag detection |
| 06 | [06-smart-cases-and-pos-reconciliation.md](06-smart-cases-and-pos-reconciliation.md) | Smart cases, trays, "left case but not sold" alerts, switch detection |
| 07 | [07-ai-video-analytics.md](07-ai-video-analytics.md) | Concealment detection, pose estimation, object tracking, face recognition |
| 08 | [08-exit-controls.md](08-exit-controls.md) | Buzz-out doors, vestibules, metal detectors, scanners, staff exits |
| 09 | [09-theft-methods-and-red-flags.md](09-theft-methods-and-red-flags.md) | How thieves operate (switches, palming, distraction teams) and warning signs |
| 10 | [10-staff-procedures.md](10-staff-procedures.md) | Showing procedures, opening/closing, response to alerts, training |
| 11 | [11-insider-theft.md](11-insider-theft.md) | Employee theft controls, audits, access logs |
| 12 | [12-legal-considerations.md](12-legal-considerations.md) | Detaining suspects, searching, privacy, biometrics, signage |
| 13 | [13-insurance-and-crime-networks.md](13-insurance-and-crime-networks.md) | Jewellers' block insurance, requirements, industry alert networks |
| 14 | [14-system-designs-and-budgets.md](14-system-designs-and-budgets.md) | Example setups by store size, integration, rough cost ranges |
| 15 | [15-checklists.md](15-checklists.md) | Daily, weekly, incident and audit checklists |

## Diagrams

| Image | Shows |
|---|---|
| [layered-defense.svg](images/layered-defense.svg) | Deter / detect / delay / respond / recover layers |
| [store-floor-plan.svg](images/store-floor-plan.svg) | Example store layout with cameras, sensors, panic buttons, vestibule, RFID portals |
| [detection-chain.svg](images/detection-chain.svg) | The 5-stage theft detection chain + POS reconciliation |
| [counter-ai-detection.svg](images/counter-ai-detection.svg) | Overhead counter camera: AI detects a ring being palmed |
| [rfid-exit-portal.svg](images/rfid-exit-portal.svg) | How an RFID exit portal flags an unsold item |
| [item-state-reconciliation.svg](images/item-state-reconciliation.svg) | Item status tracking: in safe → in case → on mat → sold / returned / missing |
| [dori-resolution.svg](images/dori-resolution.svg) | Camera pixel density needed for detect / observe / recognise / identify |
| [entrance-camera-angle.svg](images/entrance-camera-angle.svg) | Good vs bad entrance camera mounting |

All diagrams are original illustrations (SVG) made for this guide.

## Quick answer: "How do I catch someone leaving with hidden jewellery?"

1. **The item tells you it's missing**: RFID tag + smart case / tray sensors + POS matching.
2. **A camera saw the concealment**: overhead counter cameras + AI concealment alerts.
3. **The exit stops or flags them**: RFID/EAS portal with booster-bag detection, buzz-out door.
4. **Staff procedure makes it hard in the first place**: one item at a time, tray counts,
   never turn away, check every returned piece.
5. **Respond lawfully**: alert, don't fight, call police, preserve video. See file 12.

See [04-theft-detection-overview.md](04-theft-detection-overview.md) for the full detail.

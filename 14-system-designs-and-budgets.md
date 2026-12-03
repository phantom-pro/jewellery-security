# 14 — Example System Designs and Budgets

> Cost ranges are **rough indicative figures in USD** for hardware + installation, and vary
> widely by country, supplier, store size and existing infrastructure. Use them for
> planning only and get **at least three quotes** from certified integrators.

---

## 1. Tier 1 — Small independent store (1–2 counters, low to moderate stock)

### Design
| Layer | Components |
|---|---|
| Physical | Laminated cases (P6B / UL 972), high-security case locks, TL-15 / EN grade III–IV safe, shutter |
| Entry | Buzz-in / buzz-out door with intercom and camera |
| Alarm | Grade 3 intrusion alarm, dual-path monitoring, 2–4 panic buttons + 2 pendants |
| CCTV | 6–10 IP cameras (entrance ID, exit ID, overhead per counter, floor, safe, exterior), NVR + cloud backup, public-view monitor |
| Analytics | Basic AI on cameras: person detection, loitering, line crossing |
| Detection | **Procedures** (one item, slotted trays, count in/out), daily manual count |
| Network | Crime-alert network membership |

### Indicative cost
| Item | Range (USD) |
|---|---|
| Cases & glazing upgrade | 3,000 – 15,000 |
| Safe (TL-15 class) | 3,000 – 10,000 |
| Buzz door system | 1,500 – 5,000 |
| Alarm + panic | 1,500 – 5,000 + monitoring 30 – 100/month |
| CCTV (8 cameras + NVR + PVM) | 3,000 – 8,000 + cloud 20 – 100/month |
| **Total** | **~12,000 – 43,000** + monthly fees |

---

## 2. Tier 2 — Mid-size store (3–6 counters, fine jewellery, watches)

### Design
Everything in Tier 1, plus:

| Layer | Components |
|---|---|
| Physical | P7B cases, **TL-30 / EN grade V+ safe with time lock**, fog generator, bollards if street-facing |
| Entry | **Interlocking vestibule** or buzz-in/out with door hold integrated to alerts |
| Alarm | Grade 3–4, seismic sensors on safe, wall/roof protection, video-verified |
| CCTV | 16–32 cameras, overhead high-fps camera per counter, VMS with POS integration |
| **RFID** | UHF/HF tags on all fine pieces, **smart cases or mats**, **RFID exit portal**, POS integration, handheld for daily count |
| **AI analytics** | **Concealment detection** at counters, group / distraction detection, weapon / mask detection at the door |
| Booster bags | Foil detection at the entrance |
| Integration | One platform: alarm + video + RFID + POS events |

### Indicative cost
| Item | Range (USD) |
|---|---|
| Physical upgrades (cases, safe, fog) | 20,000 – 60,000 |
| Vestibule / door system | 10,000 – 40,000 |
| Alarm (grade 3–4) | 5,000 – 15,000 |
| CCTV (16–32 cameras + VMS) | 15,000 – 50,000 |
| RFID (tags, readers, portal, software) | 20,000 – 80,000 + tags ~0.30 – 3 each (on-metal / jewellery tags cost more) |
| AI analytics licences / appliances | 5,000 – 30,000 + 10 – 50/camera/month for SaaS |
| **Total** | **~75,000 – 275,000** + monthly fees |

---

## 3. Tier 3 — High-end flagship / high-value showroom

### Design
Everything in Tier 2, plus:

| Layer | Components |
|---|---|
| Physical | P8B / bullet-resistant glazing, **TRTL / grade VII+ vault**, crash-rated bollards, reinforced shop front |
| Entry | Bullet-resistant **mantrap with weapon detection** and single-occupancy control |
| Showing | **Private showing rooms** with their own cameras, smart tables, panic buttons |
| Guarding | Uniformed or plain-clothes security officer during opening hours. Remote video guarding after hours |
| Analytics | Multi-camera Re-ID across the store, LPR outside, (legally reviewed) watch-list alerts |
| Staff exit | RFID portal + controlled staff entrance, lockers |
| Monitoring | 24/7 remote monitoring centre with video verification |

### Indicative cost
**~250,000 – 1,000,000+**, plus guarding (often the largest ongoing cost) and monitoring.

---

## 4. Integration architecture

```
                         ┌───────────────────────────────┐
                         │  Security management platform │
                         │  (VMS / PSIM)                 │
                         └──────────────┬────────────────┘
          ┌───────────────┬─────────────┼──────────────┬────────────────┐
          │               │             │              │                │
     ┌────▼────┐    ┌─────▼─────┐  ┌────▼────┐   ┌─────▼─────┐    ┌─────▼─────┐
     │ Cameras │    │  Alarm    │  │  RFID   │   │ POS / ERP │    │  Door /   │
     │ + AI    │    │  panel    │  │ readers │   │ inventory │    │  access   │
     └────┬────┘    └─────┬─────┘  └────┬────┘   └─────┬─────┘    └─────┬─────┘
          │               │             │              │                │
          └───── events: concealment, case open, item left mat, sold, ──┘
                         exit tag, panic, door forced
                                        │
                      ┌─────────────────▼──────────────────┐
                      │  Rules engine → alerts (staff phone,│
                      │  earpiece, manager, monitoring ARC) │
                      │  + automatic video clips            │
                      └─────────────────────────────────────┘
```

### Integration must-haves
- **Time sync** (NTP) on all devices.
- **Item ID** shared between RFID, POS and inventory.
- **Event → video bookmark** for every security event.
- **Open APIs / standard protocols** (ONVIF for cameras, standard alarm protocols, REST APIs
  for RFID and POS).
- **Network security**: a separate VLAN for security devices, changed default passwords,
  firmware updates, no cameras exposed directly to the internet, VPN for remote access, MFA
  on cloud accounts.
- **Power backup**: UPS for network, NVR, readers and door controllers. Battery for the alarm.

---

## 5. Prioritising with a limited budget

If you can't do everything at once, this order usually gives the most protection per dollar:

1. **Procedures and training** (nearly free, biggest impact on palming and switches).
2. **Buzz-in / buzz-out door** (stops grab-and-run, filters masked people).
3. **Rated safe + monitored alarm + panic buttons** (insurance requirement, robbery and
   burglary).
4. **Good CCTV**: entrance ID camera + **overhead counter cameras** + off-site recording.
5. **Laminated / rated case glass.**
6. **Item-level records** (photos, weights, inscriptions) for all high-value stock.
7. **RFID** on high-value stock with a closing count, then add smart mats and an exit portal.
8. **AI concealment analytics** on counter cameras.
9. **Fog generator, vestibule, bollards** based on risk assessment.

---

## 6. Choosing an integrator

Ask for:
- **Certifications**: e.g. NSI/SSAIB (UK), UL listed (US), VdS (DE), or local equivalents.
- **References** from other jewellers.
- **Experience** with RFID on metal and with jewellery-specific case systems.
- A **written risk assessment and design** before the quote.
- **Maintenance contract** with response times.
- Clear **ownership of data and passwords** (you must hold admin access).
- **Cybersecurity** practices.

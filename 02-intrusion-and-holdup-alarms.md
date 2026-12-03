# 02 — Intrusion and Hold-Up Alarms

Two different alarm systems work together:

- **Intrusion alarm**: for when the store is **closed** (break-ins).
- **Hold-up / panic alarm**: for when the store is **open** (robberies, threats).

---

## Part A — Intrusion alarm (after hours)

### 1. Detection devices

| Device | Detects | Where |
|---|---|---|
| **Magnetic door/window contacts** | Opening of doors, windows, shutters, hatches | Every external opening, safe-room door |
| **PIR motion sensors** | Body heat moving across zones | Sales floor, back office, corridors |
| **Dual-tech sensors (PIR + microwave)** | Motion confirmed by two technologies, fewer false alarms | Areas with heaters, sunlight, air vents |
| **Glass-break detectors** | Sound/frequency signature of breaking glass | Near shop front and display cases |
| **Shock / vibration sensors** | Hammering or cutting on glass, walls, cases | Shop front, display cases, shared walls |
| **Seismic sensors** | Drilling, cutting, thermal lance, explosives | Safe body, vault walls, strong-room walls |
| **Beam / curtain sensors** | Crossing of infrared beams | Along shop front, skylights, roof voids |
| **Ceiling / wall break-through protection** | Attack through roof or a neighbouring unit | Roof void, shared walls (a common attack route on jewellers) |
| **Safe / case contacts** | Opening of the safe or individual cases | Safe door, cases left stocked |
| **Smoke / heat** | Fire, and some thermal cutting | Safe room, general |

**Attackers often come through walls or roofs** from an empty unit next door or above.
High-value stores protect **all six surfaces** of the stock area, not just doors and windows.

### 2. Alarm grading (Europe — EN 50131)

| Grade | Risk level | Typical use |
|---|---|---|
| 1 | Low | Home, low-value |
| 2 | Low–medium | Most homes, small shops |
| **3** | **Medium–high** | **Jewellers (typical minimum)**, pharmacies, high-value retail |
| **4** | **High** | High-value jewellers, banks, bullion, government |

Grade 3–4 systems need anti-masking detectors (they detect someone spraying or covering the
sensor), tamper protection, battery backup and monitored signalling.

US equivalents: **UL 681** (installation and classification of burglar alarms), **UL 1610 /
UL 827** (central-station alarm services). Insurers often ask for a **UL Certificate**
(e.g. Mercantile Safe and Vault, Extent 3, Line Security).

### 3. Signalling: getting the alarm out

Attackers commonly **cut phone lines or jam cellular signals** before breaking in.

- **Dual-path signalling**: two independent paths (e.g. IP/broadband + 4G/5G cellular).
- **EN 50136** sets categories for alarm transmission systems (e.g. **DP3/DP4** for
  high-risk sites). Higher categories need faster fault reporting.
- **Line-fault / path-failure monitoring**: if a path drops, the monitoring centre is alerted
  within seconds to minutes. A loss of signal is treated as a **possible attack**.
- **Jamming detection**: the panel reports radio jamming.
- **Battery backup** for the panel and communicators (often 12–24+ hours), plus a UPS for
  cameras and recorders.

### 4. Monitoring and response

- **24/7 Alarm Receiving Centre (ARC) / Central Station**, ideally certified (UL listed, or
  EN 50518 in Europe).
- **Alarm verification** gets faster police response, and in many areas is required for any
  response at all:
  - **Sequential verification**: two different sensors trigger in sequence.
  - **Video verification**: the ARC views live camera footage.
  - **Audio verification**: listen-in microphones.
- **Keyholder response**: a staff member or guard company attends, never alone if a break-in
  may be in progress.
- **Police URN / priority response** schemes, depending on the country.

### 5. Arming and disarming

- **Individual user codes** for audit (who disarmed and when).
- **Duress code**: disarms normally but sends a silent hold-up alarm. This protects staff
  forced to open up.
- **Opening and closing windows**: the ARC is alerted if the system is disarmed outside
  normal hours, or not armed by the expected time.
- **Two-person opening**: one person enters and checks, the other waits outside and calls
  for help if the agreed "all clear" signal isn't given. See file 10.

---

## Part B — Hold-up / panic alarms (business hours)

### 1. Devices

| Device | Notes |
|---|---|
| **Fixed panic buttons (PA / hold-up buttons)** | Under counters, at the till, in the back office and safe room. Two-button or cover-protected types prevent accidental use |
| **Wireless pendants / wristbands** | Worn by staff, so they can trigger from anywhere on the floor |
| **Foot rails / foot switches** | Can be triggered without visible hand movement |
| **Money clip / "bill trap"** | Classic for tills: lifting the last note triggers it |
| **Duress codes** | On the alarm keypad and safe lock |
| **Mobile app panic** | Smartphone button, with location if supported |

### 2. What a hold-up alarm should do

A hold-up alarm is usually **silent**. The robber must not know it's been triggered, because
a loud alarm can make robbers violent.

On trigger, the system can:

1. Send a **priority hold-up signal** to the ARC / police.
2. **Start recording** all cameras at high quality and flag the timeline.
3. Push a **live video feed** to the ARC.
4. Optionally **lock the exit** or hold the vestibule. Use with care, because trapping an
   armed robber inside with staff can be dangerous.
5. Optionally trigger **fog** (only if staff safety has been assessed).
6. Silently alert **other staff / managers** via phone.

### 3. Placement rules

- Reachable **without obvious movement** from every counter.
- At least one in **each room** (sales floor, back office, safe room, workshop).
- Pendants for staff who move around.
- **Test monthly** with the ARC (put the account "on test" first).

---

## Part C — Integration

Good systems are integrated rather than separate boxes:

- **Alarm ↔ CCTV**: alarm events bookmark video and send clips to the ARC.
- **Alarm ↔ access control**: door forced or held open triggers an alarm.
- **Alarm ↔ fog / strobes / sirens**: rules for each event type.
- **Alarm ↔ RFID / case sensors**: a case opened after hours or a tag at the exit raises an
  alarm (see files 05–06).
- A **single management platform** (PSIM / VMS with alarm integration) gives one screen for
  all events.

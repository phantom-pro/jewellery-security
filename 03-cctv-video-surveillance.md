# 03 — CCTV and Video Surveillance

CCTV in a jewellery store has four jobs:

1. **Deter**: visible cameras and public-view monitors.
2. **Detect**: live monitoring and AI analytics (file 07).
3. **Identify**: clear faces and details for police.
4. **Prove**: evidence for prosecution, insurance claims and switch disputes.

---

## 1. Resolution requirements: DORI

![DORI resolution levels](images/dori-resolution.svg)

**EN 62676-4** defines four levels, measured in pixels per metre (px/m) at the target:

| Level | px/m | What you can do | Typical use |
|---|---|---|---|
| **Detect** | 25 | See that a person is present | Perimeter, car park overview |
| **Observe** | 63 | See actions, clothing colour | General sales floor |
| **Recognise** | 125 | Recognise a known person | Aisles, counters |
| **Identify** | 250+ | Identify a stranger beyond reasonable doubt | **Entrance, exit, counters** |

Rule of thumb for jewellery stores: **Identify (250+ px/m) at every entry/exit and every
showing counter**. Counter-top views often need **even higher detail** (500–1000 px/m) to
see small items being palmed.

Quick calculation:

- px/m = horizontal resolution ÷ width of scene in metres.
- Example: a 4 MP camera (2688 px wide) covering a 2.5 m wide doorway gives about
  **1075 px/m**, which is excellent identification.

---

## 2. Camera positions

![Camera positions on an example floor plan](images/store-floor-plan.svg)

### Must-have views

| Position | Purpose | Camera type |
|---|---|---|
| **Entrance, face-height, looking in** | Clear face of everyone entering | Fixed, narrow field, WDR (handles backlight from the street) |
| **Exit, face-height, looking at people leaving** | Second face shot, and shows if they carry anything | Fixed, WDR |
| **Overhead each showing counter** | See the tray, items, both customer and staff hands. **The key camera for detecting palming and switches** | Fixed, high-res, looking straight down |
| **Angled counter view (customer side)** | Customer face + upper body + hands | Fixed or varifocal |
| **Sales floor overview** | Movement, groups, loitering | Wide or 360° fisheye |
| **Till / POS** | Transactions, cash handling, refunds | Fixed, synced with POS data |
| **Safe / safe room** | Who opens the safe, what is removed | Fixed |
| **Back office / workshop / repair bench** | Insider theft, repair switch disputes | Fixed |
| **Staff entrance / delivery door** | Who enters and leaves the back of house | Fixed |
| **Exterior / street / car park** | Vehicles, lookouts, approach and escape | Bullet/PTZ + LPR (file 07) |
| **Window displays** | Window smash, people casing displays | Fixed |

### Placement tips

![Entrance camera mounting: good vs bad angle](images/entrance-camera-angle.svg)

- **Faces at entry**: mount at about 2.0–2.5 m, angled shallowly (under ~15–20° down) so caps
  and hoods don't hide the face.
- Avoid **backlight**: use WDR cameras, or extra lighting just inside the door.
- **Overhead counter cameras** should cover the whole showing mat plus a margin, so hands
  moving toward pockets, sleeves or bags stay in frame.
- **Cover every case** from at least one angle. Ideally cover high-value cases from two.
- Use **tamper detection**: an alert if a camera is covered, sprayed, moved or defocused.

---

## 3. Camera technology

| Feature | Why it matters |
|---|---|
| **4–8 MP+ IP cameras** | Detail for small items and faces |
| **High frame rate (25–30 fps) on counters** | Palming takes a fraction of a second. Low fps misses it |
| **WDR (wide dynamic range)** | Doorways with bright daylight behind |
| **Low-light / IR** | After hours, alarm verification |
| **Good optics / correct lens** | Resolution is useless if the lens is too wide |
| **Edge analytics** | AI runs on the camera itself (file 07) |
| **Audio** | Optional and **legally restricted** in many places, so check before enabling |
| **360° fisheye** | Floor overview with one camera, but less detail per person |
| **PTZ** | Operator-controlled zoom outside. Not a substitute for fixed coverage |

---

## 4. Recording and storage

- **NVR / VMS** (network video recorder / video management system).
- **Continuous recording** on all cameras (not motion-only, which can miss slow events),
  plus **event bookmarks**.
- **Retention**: typically **30–90 days**. Insurers and local law may set a minimum or a
  maximum. Store incident footage separately for as long as needed.
- **Off-site / cloud backup** so robbers can't take or smash the recorder. Common options:
  - Cloud recording, or a cloud copy of key cameras.
  - A second NVR at another location.
  - **Hidden or locked recorder** with tamper alarm.
- **Time sync** (NTP) across cameras, POS and alarm, so events line up exactly. This is vital
  for evidence.
- **Watermarking / signed export**, so footage is accepted as unaltered evidence.

---

## 5. Live monitoring

- **Staff monitor**: a screen behind the counter showing door and floor views.
- **Public-view monitor (PVM)** at the entrance: shows customers their own face on screen.
  This is a strong, proven deterrent.
- **Remote video monitoring** (guard centre): operators watch during risky periods
  (opening, closing, after hours) and respond to analytics alerts.
- **Mobile app** for managers.

---

## 6. CCTV and POS integration

- **POS overlay**: transaction text appears on the video (item, price, refund, void,
  discount).
- **Searchable**: "show me all refunds over $X" goes straight to the video of each one.
- Catches **refund fraud, sweethearting, voids and discount abuse** (see file 11).
- Combine with **RFID / case events** so you can search for "item removed from case 4 with
  no sale" (file 06).

---

## 7. Evidence handling

When an incident happens:

1. **Don't overwrite**: export or lock the footage immediately.
2. Export **all relevant cameras**: entry, counter, floor, exit and exterior, from
   **arrival to departure**, plus several minutes either side.
3. Include **earlier visits** by the same person (casing). Face search and attribute search
   help here (file 07).
4. Use the VMS **native export with player and signature**, plus an MP4 for convenience.
5. Record who exported it and when (**chain of custody**).
6. Give a copy to police and keep the original.
7. Capture **stills**: best face shot, vehicle and plate, the concealment moment.

---

## 8. Common CCTV mistakes

- Cameras too high: you see the tops of heads and caps, not faces.
- Wide lenses on counters: you can see the counter but not a ring being palmed.
- Motion-only recording that misses events.
- The recorder on a shelf in the shop, taken by robbers.
- No one checks the cameras work, and they've been offline for weeks.
- Clocks not synced, so evidence timelines don't match.
- Low frame rates (5–10 fps) on counters.

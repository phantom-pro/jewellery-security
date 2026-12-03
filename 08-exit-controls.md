# 08 — Exit Controls

The exit is the **last chance** to stop concealed jewellery leaving. Exit controls either
**detect** the item (tags, metal), **delay** the person (locked door, vestibule), or
**identify** them for later (cameras).

> ⚠️ Fire and emergency exit laws **always take priority**. Every locking arrangement must
> let people escape in an emergency (fire alarm release, push-bar override, delayed-egress
> devices where permitted). Check with your local fire authority and building code.

---

## 1. Buzz-out (controlled exit) door

### How it works
- The door is locked both ways. Staff release it for entry (buzz-in) **and** exit (buzz-out).
- Normally staff release it automatically for every leaving customer, with no delay or
  friction.
- When an alert is active (RFID exit alarm, AI concealment alert, missing item), staff
  **don't release it immediately**. They speak to the customer, call a manager or call
  police.

### Benefits
- Simple and cheap. Works with any detection technology.
- Stops grab-and-run completely.
- Strong psychological deterrent: thieves see they can't simply walk out.

### Risks and limits
- **Legal**: refusing to let someone leave may be **detention / false imprisonment** unless
  your local law allows it. See file 12.
- **Safety**: trapping a violent or armed person inside with staff can be dangerous. Policy
  should say: **if the person becomes violent or shows a weapon, release the door and let
  them go.**
- Must have **fire-safe override**.

---

## 2. Interlocking vestibule (mantrap)

Two doors with a small space between them, and only one open at a time.

### Exit process
1. The customer enters the vestibule from the shop. The inner door closes behind them.
2. Detection runs in the vestibule:
   - RFID portal antennas.
   - Metal / foil detection.
   - Identification camera.
3. If clear, the outer door releases automatically or by staff.
4. If there's an alert, the outer door stays locked and staff respond according to policy.

### Options
- **Automatic mode** (no alert = automatic release) for normal customer flow.
- **Single-occupancy** sensors (weight, 3D camera), so only one person at a time.
- **Bullet-resistant** glazing.
- **Weapon detection** on entry.
- **Intercom** between vestibule and staff.

### Considerations
- Accessibility: wheelchairs, prams. Must meet disability access laws.
- Same **legal and safety** issues as buzz-out doors, often more serious because the person
  is physically enclosed.
- Cost and space.

---

## 3. RFID / EAS exit portals

![RFID exit portal](images/rfid-exit-portal.svg)

See file 05 for full detail. Summary:
- Detect **tagged, unsold** items passing the door.
- RFID identifies **which item**.
- Combine with **booster-bag (foil) detection**.
- Can trigger a **door hold** automatically, or leave the decision to staff.

---

## 4. Metal detectors

### Walk-through metal detectors (WTMD)
- Multi-zone detectors show **where on the body** metal is located.
- **Problem in jewellery retail**: customers wear their own jewellery, watches, keys,
  phones, belts and underwire. False alarms would be constant.
- **Where they're used**:
  - **Staff exits** in diamond cutting, gold refining, manufacturing, wholesale and vaults.
  - Some **high-security showrooms** in certain markets, mainly for **weapon detection on
    entry**, not jewellery on exit.
- Staff-exit screening needs **clear employment policy, consent, privacy safeguards** and
  usually employee representation or legal review.

### Hand-held metal detectors (wands)
- Used together with WTMD for secondary screening.
- Staff should **not search customers** without consent. Police do that. See file 12.

### Weapon-detection systems (entry)
- Newer **sensor-based (magnetometer / AI) systems** detect weapons as people walk in, with
  fewer alarms from small items like keys and phones.
- Useful for **robbery prevention** at entry, not for detecting stolen jewellery on exit.

---

## 5. Body scanners and X-ray

| Technology | Detects | Use |
|---|---|---|
| **Millimetre-wave body scanners** | Objects under clothing | Airports. Rarely legal or acceptable for retail customers |
| **Low-dose X-ray body scanners** | Objects **inside** the body (swallowed / internal concealment) | **Diamond mines and processing plants** for employees, under specific mining laws and medical/legal oversight |
| **Baggage X-ray** | Items in bags | Staff bags in factories and wholesale. Rarely for customers |

**For retail jewellery stores, body scanners and X-ray on customers are generally not
legal, proportionate or practical.**

---

## 6. Staff exit controls

Employee theft is a major loss source (file 11). Staff exits should have:

- **A separate staff entrance**, access-controlled with individual cards or codes.
- **CCTV** with identification-level coverage.
- **RFID portal** on the staff / back-office door: detects unsold stock leaving through the
  back.
- **Bag policy**: personal bags kept in lockers away from stock areas, or clear bags
  required.
- **Random or routine exit checks** if lawful and in the employment contract.
- In manufacturing / wholesale: **WTMD + secondary screening**, a **no-personal-items** rule
  on the work floor, and uniforms without pockets.

---

## 7. Exit identification

Even if you can't stop someone, **identify them**:

- **Exit face camera**, identification level (250+ px/m), placed where people naturally look
  up (near the door handle or a sign).
- **Full-body camera** (clothing, shoes, bag).
- **Exterior camera + LPR** for the getaway vehicle.
- **Automatic event clip** when an exit alarm fires.

---

## 8. Exit response decision tree

```
Exit alert (RFID / AI / missing item)
          │
          ▼
Is the person showing a weapon or violent?
   ├── YES ─► Release door. Do NOT confront. Panic button. Observe & remember. Call police.
   └── NO
          │
          ▼
Is there strong evidence (item ID alarm + video / staff saw concealment)?
   ├── NO (single weak signal) ─► Polite customer service: "Can I help you with anything else?"
   │                              Watch, review video, recount items. Don't accuse.
   └── YES
          │
          ▼
Polite approach (manager, two staff present):
  "Excuse me, I think the ring you were looking at may have been accidentally taken -
   could you check for us?"
          │
   ├── Item returned ─► Thank, recover, record incident, decide on ban / report
   └── Refuses / tries to leave
          │
          ▼
Follow LOCAL LAW (file 12):
  - Where lawful, may wait for police for a reasonable time without force
  - Otherwise let them go; you have ID video, face, vehicle → report to police
  - NEVER use force beyond what law permits; NEVER search them yourself
```

# 04 — Theft Detection Overview: Catching People Leaving With Concealed Jewellery

This is the core file. It explains the **full detection chain**, from the moment an item
leaves its case to the moment someone reaches the door.

---

## 1. Why this is hard

Jewellery is the hardest retail product to protect against concealment:

- **Very small**: a ring or pair of earrings can be hidden in a palm, sleeve, cuff, mouth,
  shoe, glove, hair or bandage.
- **Metallic**: metal interferes with RFID and EAS tags and blocks some radio signals.
- **Very high value per gram**: one ring can be worth thousands.
- **Hard to tag**: tags must be tiny, not damage the piece, and be acceptable on display.
- **Customers wear their own jewellery**, so a metal detector can't tell "theirs" from "ours".
- **Switch scams**: the item isn't missing. It's replaced by a fake, so a simple count looks
  correct.

So detection must use **several independent signals**.

---

## 2. The detection chain

![The theft detection chain](images/detection-chain.svg)

```
 [Item in case]  ──►  [Item shown]  ──►  [Concealment]  ──►  [Walk to exit]  ──►  [Exit]
       │                   │                  │                    │                │
  Case sensor       Tray/mat count      AI video alert       Floor tracking     RFID/EAS portal
  RFID shelf        Staff procedure     Staff observation    Staff warned       Buzz-out door
  Access log        Overhead camera     Item-missing alert   Door held          Exit camera
       │                   │                  │                    │                │
       └──────────── POS reconciliation: "item out of case, not sold, not returned" ──┘
```

### Stage 1: item leaves the case

| Signal | Technology | File |
|---|---|---|
| Case opened (by whom, when) | Electronic lock log, door contact | 01, 06 |
| Which item left | RFID shelf antenna, weight/tray sensor | 05, 06 |
| Video of the opening | Camera bookmark triggered by case event | 03 |

### Stage 2: item shown to the customer

| Signal | Technology | File |
|---|---|---|
| Item placed on the showing mat | Smart mat (RFID or weight), overhead camera | 06, 07 |
| Count of items out | Tray slots, staff procedure (one at a time) | 06, 10 |
| Time item is out | RFID dwell timer, "item out more than X minutes" alert | 06 |

### Stage 3: concealment attempt

| Signal | Technology | File |
|---|---|---|
| Hand moves from mat to body or bag | AI pose estimation / action recognition | 07 |
| Item disappears from mat without going back to staff | AI object tracking, RFID mat read lost | 06, 07 |
| Switch: returned item is different | RFID ID mismatch, missing tag, weight change, loupe check | 06, 10 |
| Distraction team pattern | AI group detection, staff awareness | 07, 09 |

### Stage 4: movement toward the exit

| Signal | Technology | File |
|---|---|---|
| Person tracked from counter to door | Multi-camera person re-identification | 07 |
| Fast walking, sudden leaving | Speed / direction analytics | 07 |
| Staff warned | Earpiece, phone push, screen pop-up with clip | 07, 10 |

### Stage 5: exit

| Signal | Technology | File |
|---|---|---|
| Tagged unsold item passes door | RFID exit portal, EAS gate | 05 |
| Shielded (foil) bag present | Metal / foil detection in pedestals | 05 |
| Door won't release | Buzz-out / interlock door | 08 |
| Exit face shot | Identification camera | 03 |

### Throughout: reconciliation

Every item that left a case must end in one of three states:

1. **Returned** to the case (tag read back in the case).
2. **Sold** (POS sale linked to that item ID).
3. **Approved removal** (repair, photography, transfer), logged by staff.

**Anything else is an exception.** The system alerts, attaches the video and a staff
member investigates. This catches theft that every other layer missed, though sometimes
only minutes later.

---

## 3. Comparison of detection technologies

| Technology | Detects concealment? | Detects at exit? | Defeated by | Cost | Notes |
|---|---|---|---|---|---|
| **Staff procedures** | Yes (best) | — | Distraction, poor training | Low | Most effective single layer |
| **Overhead counter cameras + review** | After the fact | — | Blind spots, low resolution | Low–Med | Essential evidence |
| **AI concealment analytics** | Yes, in real time | — | Body blocking, crowds | Med | False positives, needs tuning |
| **RFID smart case / mat** | Yes (item left mat) | — | Tag removed/shielded (still shows "missing") | Med–High | Also catches switches |
| **RFID exit portal** | — | Yes | Tag removed, foil bag | Med–High | Tells you *which* item |
| **EAS gate** | — | Yes | Tag removed, foil bag | Low–Med | Better for fashion jewellery |
| **Foil / booster-bag detector** | — | Yes (detects the bag) | Non-metal concealment | Low–Med | Add-on to EAS/RFID |
| **POS reconciliation** | Yes (after the fact) | — | Insider collusion | Low (software) | Final safety net |
| **Buzz-out / interlock door** | — | Stops exit | Legal limits, staff hesitation | Med | Needs clear policy |
| **Walk-through metal detector** | — | Partly | Customer's own jewellery | Med | Staff exits, not customers |

---

## 4. Real-world scenarios

### Scenario A: palming a ring during showing

![Overhead counter camera detecting a ring being palmed](images/counter-ai-detection.svg)
- **Without the layers**: the customer sees five rings, palms one, says "I'll think about
  it", leaves. Staff notice 30 minutes later.
- **With the layers**:
  - The one-item rule means only one ring is out at a time, so a missing ring is obvious.
  - The RFID mat loses the tag, and an alert fires: "Ring #A1234 left mat, not returned".
  - The AI flags "hand to pocket" on the overhead camera.
  - Staff stop the showing and politely ask for the ring back.
  - If the customer walks off, the exit portal detects the tag and the door isn't released.

### Scenario B: switch with a fake
- **Without the layers**: the customer holds a ring, swaps it with a cubic zirconia copy in
  their hand, and returns the fake.
- **With the layers**:
  - The returned ring has no RFID tag or the wrong ID, and the case/mat reports a mismatch.
  - Staff check every returned item: tag, weight, loupe, laser inscription.
  - The overhead camera clip shows the swap.

### Scenario C: distraction team
- One person asks for several items and talks loudly. A second person reaches over or
  pockets an item the staff member put down.
- **Detection**:
  - The AI flags multiple people at one counter, and a hand entering a staff-side area.
  - The one-item rule means nothing is left lying unattended.
  - A second staff member is called to the counter (procedure, file 10).

### Scenario D: grab and run
- The customer grabs a tray or chain and runs.
- **Detection and delay**:
  - The door is locked (buzz-in/out), so they can't get out.
  - An interlock holds them in the vestibule, or the door simply doesn't release.
  - Staff press the panic button. They don't chase or fight (file 10).

### Scenario E: foil-lined bag
- A thief carries a bag lined with foil to block tags.
- **Detection**:
  - The foil detector at the entrance alerts as the bag comes in, so staff watch closely.
  - The item still shows "missing" on the case/mat/reconciliation even if the exit can't
    read it.

---

## 5. Key design principles

1. **Item-level identity**: every high-value piece has a unique ID (tag, photo, weight,
   inscription). Without it, you can't prove what's missing or detect switches.
2. **Detect early, at the counter**, not just at the door. Once a thief is at the door,
   options are limited and risky.
3. **Multiple independent signals.** Each one can be beaten. All together rarely are.
4. **Fast, specific alerts**: tell staff *which item*, *which counter*, *which person*, with
   a video clip, within seconds.
5. **Clear response policy**: staff know exactly what to do (and not do) when an alert
   fires. See files 10 and 12.
6. **Reconcile everything daily**: every item accounted for at closing.

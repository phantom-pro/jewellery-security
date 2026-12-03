# 07 — AI Video Analytics for Theft and Concealment Detection

AI video analytics turns cameras from "record and review later" into **real-time
detectors**. For concealment, the goal is to spot **the act of hiding an item** and warn
staff before the person leaves.

---

## 1. How it works technically

### Processing pipeline

```
Camera frames ─► Person detection ─► Tracking ─► Pose estimation ─► Object detection
                                                    │                    │
                                                    └──► Action recognition ◄──┘
                                                               │
                                                     Rules / risk scoring
                                                               │
                                              Alert (clip + location + person)
```

| Stage | What it does | Typical models / methods |
|---|---|---|
| **Person detection** | Finds every person in the frame | CNN / transformer detectors (YOLO-family, DETR-style) |
| **Multi-object tracking** | Gives each person an ID and follows them across frames | ByteTrack, DeepSORT-type trackers |
| **Re-identification (Re-ID)** | Follows the same person across **different cameras** (counter to door) | Appearance embeddings (clothing, body shape) |
| **Pose estimation** | Finds body keypoints: wrists, elbows, shoulders, hips, head | Keypoint models (OpenPose / HRNet / RTMPose-style) |
| **Hand / object detection** | Finds hands, items on the mat, trays, bags | Custom-trained detectors on jewellery scenes |
| **Action recognition** | Classifies short sequences: "hand to pocket", "hand to mouth", "hand into bag", "item handover" | Spatio-temporal models (3D CNNs, video transformers, skeleton-based GCNs) |
| **Rules / scoring** | Combines signals into a risk score and decides when to alert | Rule engine + ML scoring |

### Where it runs
- **Edge**: on the camera or a small box in the store. Fast, works offline, video stays
  local (better for privacy).
- **On-premise server** with a GPU: more cameras, more complex models.
- **Cloud**: easy to update, but needs bandwidth and raises privacy questions.

---

## 2. What concealment analytics can detect

![AI concealment detection on an overhead counter camera](images/counter-ai-detection.svg)

### Concealment behaviours

| Behaviour | Detection approach |
|---|---|
| **Hand to pocket** (trousers, jacket, inner pocket) | Wrist keypoint moves from mat zone to hip/chest zone, holding pose |
| **Hand into sleeve / cuff** | Hand disappears into the opposite arm area |
| **Hand to mouth** (swallowing or holding in mouth) | Wrist to face keypoint, after holding an item |
| **Hand into bag / purse / coat on counter** | Hand enters a detected bag region |
| **Hand under counter / below camera view** | Hand leaves the visible area holding an item |
| **Item handover to companion** | Item tracked from person A's hand to person B |
| **Dropping item to floor / shoe / sock** | Item tracked downward out of the mat zone |
| **Item disappears from the mat** | Object count on the mat drops without a staff hand returning it |
| **Palm-down "covering" gestures** | Hand rests flat over an item, then slides away |
| **Tag manipulation** | Repeated fine hand movements on one item (twisting, pulling a tag) |

### Contextual behaviours (raise the risk score)

| Behaviour | Why it matters |
|---|---|
| **Group of 2–4 entering together, then splitting** | Distraction team pattern |
| **Two or more people at one counter, one engaging staff** | Distraction while the other acts |
| **Reaching across the counter** | Grabbing staff-side items |
| **Loitering**: long time in store with little engagement | Casing |
| **Repeated visits** in days or weeks (with face / Re-ID) | Casing, planning |
| **Looking around / at cameras / at staff** (head-pose) | Nervous scanning before an act. Weak signal alone |
| **Covering the face**: hat pulled down, mask, hood, sunglasses indoors | Avoiding identification |
| **Fast exit** right after handling items | Leaving with an item |
| **Running** | Grab-and-run |
| **Crowd surge at the door** | Flash-mob theft |

**No single behaviour proves theft.** Systems combine several signals, for example:

```
risk = item_handled + concealment_gesture + item_missing_from_mat + fast_exit
```

and alert when the score passes a threshold.

---

## 3. Object-level analytics (count the items)

The **overhead counter camera** is the most important camera for analytics:

- **Item counting on the mat**: alert when the count drops without a staff return.
- **Item hand-tracking**: which hand (customer or staff) last touched each item.
- **Staff vs customer zones**: counter split into "customer side" and "staff side". Alert
  when a customer hand enters the staff side.
- **Tray slot occupancy**: detect empty slots on a fixed-slot tray.
- **Combine with RFID** (file 06): video says "item disappeared under the customer's hand",
  RFID says "ring A1234 left the mat". Together that's a very high-confidence alert.

---

## 4. Weapon and threat detection

| Detection | Use |
|---|---|
| **Firearm detection** (visible gun) | Lock the door, silent alarm, police |
| **Hammer / axe / crowbar detection** | Smash-and-grab tools, often carried openly in raids |
| **Masked / helmeted face** | Don't release the door. Warn staff |
| **Gloves in warm weather** | Weak signal, combine with others |
| **Large bags / holdalls** | Flag for attention |

Some systems link this directly to the **door controller**: if a weapon or mask is detected
in the vestibule, the inner door won't release.

---

## 5. Face recognition and watch-lists

### How it works
1. A face is detected, then converted to a **face embedding** (numeric template).
2. It's compared to a **watch-list** (known offenders from your own incidents or a shared
   network).
3. A match above a threshold triggers an alert to staff, ideally with **human verification**
   before acting.

### Uses
- Alert when a **known shoplifter or robber** enters.
- **Repeat visit** detection (the same unknown person casing the store).
- Investigations: "find all visits by this person in the last 30 days".

### ⚠️ Legal and ethical cautions
Face recognition is **heavily regulated**. See file 12 for detail.
- **EU / UK**: biometric data is **special-category data** under GDPR. It needs a strong
  legal basis, a DPIA, signage and strict watch-list rules. The **EU AI Act** treats remote
  biometric identification as high-risk or prohibited depending on context.
- **US**: **Illinois BIPA** (written consent, private lawsuits, large damages), **Texas
  CUBI**, **Washington** and some cities ban or restrict it.
- **Accuracy and bias**: error rates can be higher for some demographic groups. Wrongly
  accusing a customer causes serious harm and legal liability.
- **Best practice**: human review of every match, short retention for non-matches, clear
  criteria for adding people to the watch-list, a removal process and signage.

### Alternatives with fewer privacy issues
- **Appearance-based Re-ID** (clothing, not face). Usually tracks a person only within one
  visit.
- **Attribute search** (e.g. "red jacket, black backpack") for investigations.
- **Licence plate recognition** in the car park, linked to known vehicles. Also regulated,
  but often less strictly.

---

## 6. Licence plate recognition (LPR / ANPR)

- Cameras read plates of vehicles entering the car park or stopping outside.
- Match against a **hot-list** of vehicles linked to previous incidents (often shared with
  police).
- Useful because **organised crews often reuse vehicles** and park nearby for the escape.
- Investigations: "which vehicles were outside during the theft?"

---

## 7. Alert delivery

Alerts must reach staff **within seconds** and be **actionable**:

| Channel | Pros | Cons |
|---|---|---|
| **Staff earpiece** (audio "check counter 2") | Hands-free, discreet | Limited detail |
| **Smartwatch vibration + text** | Discreet, quick | Small screen |
| **Phone push with video clip** | Full context | Staff must look at the phone |
| **Counter screen pop-up** | Clear for counter staff | Customer may see it |
| **Manager / remote monitoring centre** | Second opinion, can call police | Slightly slower |

**A good alert includes:**
- What: "possible concealment, hand to pocket".
- Where: "counter 2".
- Who: thumbnail of the person.
- Item: if RFID is linked, "ring A1234".
- **A 5–10 second clip.**

---

## 8. Accuracy, false positives and tuning

AI analytics are **not perfect**. Expect:

- **False positives**: customers putting hands in pockets for phones or wallets, adjusting
  clothes, scratching their face.
- **False negatives**: body blocking the view, crowded counters, skilled palming, poor
  camera angles.

### How to reduce false positives
1. **Correct camera placement**: overhead at the counter, good light, high fps (file 03).
2. **Context rules**: only alert on "hand to pocket" **while an item is on the mat** or
   right after one disappears.
3. **Combine signals**: video + RFID + item count. Two independent signals are far more
   reliable than one.
4. **Site tuning period**: run 2–4 weeks in "silent" mode, review every alert, adjust
   thresholds.
5. **Feedback loop**: staff mark alerts as true or false, and the vendor retrains or tunes.
6. **Severity levels**: low (log only), medium (counter staff), high (manager + door hold).

### KPIs to track
- Alerts per day.
- **Precision**: % of alerts that were real issues.
- **Recall**: % of known incidents that triggered an alert (tested with staged tests and
  reviewed incidents).
- Time from event to staff response.
- Losses before vs after.

---

## 9. Testing the system (red-team exercises)

Run **staged tests** with staff or a security consultant posing as customers:

- Palm a (dummy) ring and pocket it.
- Switch a test item with a dummy.
- Distraction scenario with two "customers".
- Try to leave with a tagged item in a foil bag.
- Cover the face and approach the door.

Record which layers caught each test, and fix the gaps. **Repeat quarterly.** Always tell
the alarm company and staff leadership first, and never use real police response for tests.

---

## 10. Privacy-friendly deployment checklist

- [ ] Data Protection Impact Assessment (DPIA) or local equivalent completed.
- [ ] Clear **signage** at entrances describing CCTV and analytics (and biometrics if used).
- [ ] Privacy notice updated.
- [ ] Retention periods defined (short for non-incidents).
- [ ] Access to footage restricted and logged.
- [ ] Human review before any action against a person.
- [ ] Watch-list rules: who can add, evidence needed, review and removal.
- [ ] Vendor contract covers data processing, security and location of data.
- [ ] Staff trained not to treat an AI alert as proof.

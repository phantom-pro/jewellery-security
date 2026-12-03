# 05 — RFID and EAS Item Tagging

Item tagging means **the jewellery itself reports where it is**. That's the most direct way
to detect a piece leaving the store hidden on a person.

---

## 1. EAS vs RFID at a glance

| | EAS (Electronic Article Surveillance) | RFID (Radio Frequency Identification) |
|---|---|---|
| What the tag says | "I am a tag" (1 bit: present / not present) | "I am item #A1234" (unique ID) |
| Alarm at exit | Yes | Yes, plus **which item** |
| Inventory counting | No | Yes (seconds instead of hours) |
| Detects switches | No | Yes (wrong or missing ID) |
| Smart case / mat | No | Yes |
| Tag cost | Very low | Low to moderate (on-metal tags cost more) |
| Best for | Fashion / costume jewellery, accessories | Fine jewellery, watches, high-value stock |

---

## 2. EAS technologies

| Type | Frequency | Notes |
|---|---|---|
| **Acousto-magnetic (AM)** | 58 kHz | Good detection, wide aisles, works fairly well near metal. Common in retail |
| **Radio frequency (RF)** | 8.2 MHz | Cheap paper labels. Detection weakened by metal and foil |
| **Electromagnetic (EM)** | Low frequency | Tiny strips, used in libraries and some jewellery. Short detection range |

### EAS tag formats for jewellery
- **Small hard tags** with lanyard or loop (for necklaces, bracelets, watch straps).
- **Ring tags / clip tags** that clamp around the shank.
- **Sticker labels** on price tickets or display cards (costume jewellery).
- **Spider wraps / boxes** for boxed watches and gift sets.

### Limits
- Bulky on fine jewellery, and customers don't like them.
- Can be **pulled off** (lanyard loops can be cut).
- **Foil-lined bags** block RF and weaken AM detection.
- No item identity, so no switch detection or inventory.

---

## 3. RFID technologies

| Band | Standard | Read range | Use in jewellery |
|---|---|---|---|
| **LF** 125–134 kHz | ISO 11784/5, 14223 | A few cm | Rare. Sometimes embedded in watch or high-end items |
| **HF** 13.56 MHz | ISO 15693, ISO 14443 / **NFC** | Up to ~1 m (ISO 15693) | **Smart cases, trays, counters**. Copes with metal better with proper design. Phone-readable via NFC |
| **UHF** 860–960 MHz | **EPC Gen2 / ISO 18000-63** (RAIN RFID) | 1–10+ m | **Exit portals, fast inventory, whole-store reading**. Needs on-metal tag designs |

### Jewellery RFID tag formats
- **Jewellery price tags ("dumbbell" / "butterfly" tags)** with an embedded RFID inlay, tied
  to the piece with a thin string or plastic loop. **The most common format.**
- **Ring tags**: small plastic clips around the shank.
- **On-metal micro tags** (a few mm), designed to work while touching metal.
- **Embedded tags** in display boxes, pads or trays (these track the box, not the piece).
- **Ceramic micro tags** (very small, durable), used in some high-end watch and jewellery
  manufacturing.

### Metal and RFID
Metal reflects and detunes RF energy. To fix this:
- Use **on-metal tags**, which have a spacer or special antenna design.
- Mount the tag on the **string / ticket** a few mm or cm away from the metal.
- **Tune reader antennas** on site and test with real stock.
- Use **HF** for close-range case and counter reads, and **UHF** for door portals.
- Accept that **some pieces won't read reliably** and protect those with procedure.

---

## 4. Where RFID readers go

| Location | Reader type | What it gives you |
|---|---|---|
| **Inside each display case / shelf** | HF or UHF shelf antennas | Live "item in case" status. Alert when an item leaves |
| **Showing mat / counter pad** | HF antenna under the mat | Knows which items are in front of the customer |
| **Safe / overnight trays** | Tray antennas | Confirms every item went into the safe at closing |
| **Exit portal (door)** | UHF overhead or side antennas | Alarms on unsold tagged items leaving, and identifies them |
| **Back office / workshop door** | UHF portal | Insider theft, repair movements |
| **POS / checkout** | HF/UHF desktop reader | Marks the item "sold" (disarms it for the exit portal) |
| **Handheld** | UHF handheld | Full-store inventory in minutes |

---

## 5. Exit portals: how they work

![RFID exit portal detecting an unsold item](images/rfid-exit-portal.svg)

1. Every tag ID is registered in the inventory system with a status: `in-stock`, `sold`,
   `on-repair`, `transferred` and so on.
2. At the POS, selling an item sets its status to `sold`.
3. The exit portal reads every tag that passes.
4. If a tag with status `in-stock` passes, the portal **alarms** (light, sound, or a silent
   staff alert) and **logs the item ID**, time and camera clip.
5. Staff see **exactly which item** is leaving, e.g. "18k diamond ring SKU 4471, $3,200".

### Portal types
- **Pedestal (gate) antennas** on both sides of the door. Visible, so also a deterrent.
- **Overhead / ceiling antennas**: invisible, keep the doorway clear.
- **Under-floor / mat antennas**: discreet.
- **Integrated door-frame antennas**.

### Silent vs audible alarm
- **Audible**: deters and draws attention, but may make the thief run or turn violent.
- **Silent**: alerts staff only (phone, earpiece, screen). Staff decide how to respond. Many
  jewellers prefer silent + buzz-out door.

---

## 6. Booster bags (foil-lined bags): detection

Thieves line bags, pockets, boxes or clothing with **aluminium foil or metallised film** to
block tag signals.

Counter-measures:
- **Metal / foil detection** built into some EAS and RFID pedestals. They detect the large
  metal mass **as the bag enters**, so staff are alerted before any theft.
- **Magnetometer-based detectors** at the entrance.
- **Bag policy**: some high-end stores ask customers to leave large bags at a counter or
  locker. Requires clear signage and local legal checks.
- **Reconciliation**: even if the exit misses a shielded item, the case/mat/inventory still
  shows it **missing**, so you know quickly what was taken and from where.

---

## 7. Tag removal

A thief can pull the tag off. Counter-measures:
- **Smart case / mat**: removing the tag at the counter shows as "item left mat", and the
  tag left behind on the counter is an obvious red flag.
- **Hard-to-remove attachment**: plastic locking loops or thin steel cables.
- **AI video**: flags hands working at an item ("manipulation" behaviour).
- **Procedure**: staff check the tag is attached on every returned item.
- **Tag-left-behind alert**: a tag read on the counter or floor with no item at the case.

---

## 8. Inventory benefits (the RFID business case)

Beyond theft detection, RFID pays for itself through inventory:

- **Daily full stock count in minutes** instead of hours of manual counting.
- **Opening/closing check**: every tag that went into the safe comes out, and vice versa.
- **Shrink found the same day**, not at the quarterly audit.
- **Accurate insurance records**: lists of what was in stock at any moment.
- **Memo / consignment tracking** (stock on loan from suppliers).
- **Repair tracking**: customer items in the workshop.

---

## 9. Implementation steps

1. **Survey**: stock types, metal content, case layout, door width, existing systems.
2. **Pilot**: test tags on real pieces (rings, chains, watches, earrings) with the actual
   readers. Measure the read rate.
3. **Choose tags** per product type (price-tag inlay, ring clip, on-metal micro tag).
4. **Install readers** in cases, mats, safe trays, door and POS.
5. **Integrate** with POS / inventory software (status changes on sale, return, repair,
   transfer).
6. **Integrate** with CCTV / VMS (event clips) and alarms (silent alerts).
7. **Tag all stock**, linking each tag to the item record: photo, weight, metal, stones,
   inscription.
8. **Train staff** on alerts and on the procedure for untaggable or poorly-reading items.
9. **Tune**: adjust antenna power to avoid reading tags in nearby cases (false alarms) while
   still catching items at the door.
10. **Audit**: weekly read-rate checks and monthly walk-test of the portal with a test tag.

---

## 10. Pitfalls

- **Stray reads**: a portal reads tags in a display case near the door and gives false
  alarms. Keep high-value cases away from the door, use shielding and tune power.
- **Non-reading items**: some heavy gold pieces read poorly, so protect them with procedure.
- **POS not updating status**: a sold item alarms at the door and embarrasses a real
  customer. Integration testing is critical.
- **Ignored alarms**: staff stop responding after frequent false alarms ("alarm fatigue").
  Keep the false-alarm rate low and investigate every alarm.
- **No item records**: tags are useless if the ID isn't linked to a real item description.

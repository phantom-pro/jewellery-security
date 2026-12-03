# 06 — Smart Cases, Showing Trays and POS Reconciliation

The idea: **know at every moment where every high-value piece is**, and get an alert when an
item is out of place: left the case, not on the mat, not sold, not returned.

This catches concealment **at the counter**, before the thief reaches the door. It also
catches **switches**, which no exit system can detect.

---

## 1. Smart display cases

### What they contain
- **Electronic lock** with user ID (PIN, card, fob, biometric, app).
- **Door contact**: knows when the case is open and for how long.
- **RFID shelf antennas** (HF or UHF): know which tagged items are inside.
- Optional **weight sensors** per slot or tray.
- Optional **internal camera** looking at the shelf.
- **Network link** to the inventory, VMS and alarm platform.

### Events they generate

| Event | Example alert |
|---|---|
| Case opened | "Case 4 opened by Maria, 14:32" |
| Case left open | "Case 4 open more than 60 s", "Case 4 open and no staff nearby" |
| Item removed | "Ring #A1234 removed from case 4" |
| Item returned | "Ring #A1234 returned to case 4 (out 4 min)" |
| Wrong item returned | "Unknown / untagged item placed in case 4", "Tag #B9981 belongs to case 7" |
| Item out too long | "Ring #A1234 out of case more than 10 min, not on mat, not sold" |
| After-hours opening | Alarm: "Case 4 opened while store closed" |

---

## 2. Showing mats and trays

Items are only ever shown **on a defined surface**: a velvet mat or tray in front of the
customer.

### Low-tech version (still very effective)
- **Fixed-slot trays**: each slot holds one piece. An empty slot is instantly visible.
- **Counting**: the staff member counts aloud or visibly when items go out and come back.
- **One item at a time** (or a fixed small number). See file 10.
- **Contrasting colour mats**, so small items stand out.

### Smart version
- **RFID mat**: an antenna under the mat reads which items are on it.
- **Weight-sensing tray**: detects removal of any item, even untagged ones.
- **Overhead camera with AI object detection**: counts items on the mat (file 07).

### The key alert
**"Item left the mat but did not return to the case and was not sold."**

The rule usually works like this:
1. Item A leaves case 4 (case antenna loses it).
2. Item A appears on mat 2 (mat antenna sees it).
3. Item A leaves mat 2. Then within N seconds one of these must happen:
   - Item A is read in a case again (returned), **or**
   - Item A is read at the POS / sold, **or**
   - Staff approve the movement (e.g. "taken to back for sizing").
4. If none happens, raise an **alert with the video clip** from the mat 2 overhead camera.

---

## 3. Switch detection

In a switch, the thief returns a **fake** (cubic zirconia, plated metal, lab-made copy) in
place of the real piece. Counting doesn't catch it, because the number of items is correct.

### Detection methods

| Method | How it detects a switch |
|---|---|
| **RFID ID check** | The returned item has **no tag** or the **wrong ID** |
| **Tag-on-string check** | The fake has no tag, or a copy of a tag with the wrong ID |
| **Weight check** | A precision scale detects small weight differences (gold vs plated base metal, diamond vs CZ) |
| **Diamond tester** | Thermal / electrical conductivity tester. CZ fails |
| **Loupe / microscope** | Check the **laser inscription** on the girdle, hallmarks, stamp, craftsmanship |
| **Reference photo** | Compare against the high-res item photo in the inventory record |
| **Overhead video** | Shows the swap |

**Procedure**: for high-value items, **check every returned piece** before it goes back in
the case. For diamonds, check the inscription or use a tester. See file 10.

---

## 4. POS / inventory reconciliation

![Item status tracking and reconciliation](images/item-state-reconciliation.svg)

### Item statuses

Every item ID has one status:

| Status | Meaning |
|---|---|
| `in_case` | In a display case (read by case antenna) |
| `on_mat` | On a showing mat |
| `in_safe` | In the safe (overnight / reserve stock) |
| `out_approved` | Approved removal: repair, photography, sizing, transfer, memo out |
| `sold` | Sold at POS |
| `missing` | Not seen anywhere, not sold, not approved: **exception** |

### Reconciliation checks

| When | Check | Exception |
|---|---|---|
| **Real time** | Item left the mat and isn't in a case, POS or approved | Alert in seconds |
| **Every hour** | All items with status `in_case` are read in their case | List of items not read |
| **Closing** | Every item is in the safe or a case. Sold items are gone | **Closing exception report** |
| **Opening** | Everything that went into the safe last night is there | Opening exception report |
| **Weekly / monthly** | Full RFID handheld count vs the book stock | Shrink report |

### Linking reconciliation to video

For every exception, the system automatically attaches:
- The clip from the case camera when the item was removed.
- The clip from the mat overhead camera.
- The staff ID who opened the case.
- The customer's face at the entrance (from the time window).

This turns "we lost a ring sometime this week" into "**ring A1234 was palmed at counter 2 at
14:36 by this person**" in minutes.

---

## 5. Example rules configuration

```
RULE item_out_too_long:
  IF item.status changed to (on_mat OR out_of_case)
  AND NOT (returned_to_case OR sold OR approved) WITHIN 10 min
  THEN alert(staff_phones, severity=medium, clip=[case_cam, mat_cam])

RULE item_left_mat_unresolved:
  IF item leaves mat
  AND NOT (read_in_case OR read_at_pos OR approved) WITHIN 30 s
  THEN alert(staff_phones + manager, severity=high, clip=[mat_overhead_cam])
       AND set exit_door = HOLD_ON_NEXT_EXIT_REQUEST

RULE wrong_item_returned:
  IF untagged_object_on_mat OR tag_id not_matching expected_item
  THEN alert(staff_at_counter, severity=high, text="Check returned item - possible switch")

RULE too_many_items_out:
  IF count(items on mat N) > policy_max (e.g. 2)
  THEN alert(staff_at_counter, severity=low, text="Too many items out")

RULE case_open_unattended:
  IF case.open > 60 s AND no_staff_detected_near_case
  THEN alert(manager, severity=medium)

RULE closing_reconciliation:
  AT closing_time:
  FOR each item WHERE status NOT IN (in_safe, sold, out_approved):
     add to exception_report, notify manager
```

---

## 6. Systems and vendors (categories)

Product names change often, so look for these **categories** and ask local integrators:

- **Jewellery RFID inventory systems** (tags + readers + software built for jewellers).
- **Smart showcase / smart case** suppliers.
- **Jewellery ERP / POS** with RFID integration and item-level records (photo, weight,
  stones, certificates).
- **VMS with POS and IoT integration** (to attach video to events).

### Questions to ask suppliers
1. What read rate do you achieve on **solid gold rings and chains**? Can we test with our
   own stock?
2. Can the system detect **"left mat, not returned, not sold"** in real time?
3. Does it integrate with **our POS** to set items to sold automatically?
4. Does it integrate with **our VMS** to attach clips to events?
5. How are **untaggable items** handled?
6. How is **switch detection** handled (wrong ID / no tag)?
7. What do the **closing / opening reconciliation reports** look like?
8. What happens when the **network or power fails**?

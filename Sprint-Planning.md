# 📌 Sprint Plan (Week 9 – Week 13)

---

## 🔹 Week 9 (March 2 – March 6) — Initial Development Phase

### 👤 kisaak (Admin System Core)
**Started:**
- US 03.06.01 – Browse images
- US 03.03.01 – Remove images
- US 03.05.01 – Browse profiles
- US 03.07.01 – Remove organizers
- US 03.02.01 – Remove profiles
- US 03.01.01 – Remove events  

**Work Completed:**
- Implemented core admin moderation features
- Built admin browsing system (events, users, images)

**Challenges:**
- Inconsistent Firestore structure (flat vs structured)
- Need to standardize deletion logic across entities

---

### 👤 AKzmzggg (Entrant Identity & Notification Control)
**Started:**
- US 01.02.01 – Create profile
- US 01.07.01 – Device-based identification
- US 01.04.03 – Opt-out notifications  

**Work Completed:**
- Implemented device-based authentication
- Built profile creation flow

**Challenges:**
- Device ID persistence issues
- Notification opt-out logic unclear (block creation vs delivery)

---

### 👤 csbaobao (Profile & QR System)
**Started:**
- US 01.02.02 – Update profile
- US 01.02.04 – Delete profile
- US 01.06.01 – QR code event access  

**Work Completed:**
- Profile update and deletion
- QR scanning to open event details

**Challenges:**
- Emulator QR scanning inconsistency
- Firestore sync delays after scan

---

### 👤 hongche4 (Event Discovery & Waiting List)
**Started:**
- US 01.01.01 – Join waiting list
- US 01.01.02 – Leave waiting list
- US 01.01.03 – View event list
- US 01.05.04 – View waiting list count  

**Work Completed:**
- Waiting list join/leave logic
- Event browsing UI
- Waiting list count display

**Challenges:**
- Preventing duplicate joins
- Keeping counts consistent

---

### 👤 EricDing0626 & Hudson-Jia (Organizer Event Creation)
**Started:**
- US 02.01.01 – Create public event
- US 02.01.04 – Registration period
- US 02.03.01 – Limit waiting list size
- US 02.04.01 – Upload poster
- US 02.04.02 – Update poster  

**Work Completed:**
- Event creation pipeline
- Poster upload/update
- Registration control

**Challenges:**
- Image handling (URI vs storage link)
- Event lifecycle consistency

---

## 🔹 Week 10 (March 9 – March 13) — Core Features Completion

### ✅ Overall Progress
- Core systems (entrant, organizer, admin) completed
- System became end-to-end usable

---

### 👤 kisaak
**Finished:**
- All admin moderation features  

**Challenges:**
- Cascading deletion consistency

---

### 👤 AKzmzggg
**Finished:**
- US 01.02.01
- US 01.07.01  

**Pending:**
- US 01.04.03  

---

### 👤 csbaobao
**Finished:**
- All assigned features  

---

### 👤 hongche4
**Finished:**
- Waiting list + event browsing  

---

### 👤 EricDing0626 & Hudson-Jia
**Finished:**
- Organizer event creation pipeline  

---

## 🔹 Week 11 (March 16 – March 20) — Refactor & Expansion

### 🔄 Major Refactor (Team-wide)
- UI redesign (toolbar, layout, card consistency)
- Firestore restructuring:
  - Move toward subcollections
  - Standardize models (event, notification, comment)

**Impact:**
- Required large code updates across activities and adapters
- Temporary instability during transition

---

### 👤 AKzmzggg
**Started:**
- US 01.02.03 – Event history  

---

### 👤 csbaobao
**Started:**
- US 01.01.04 – Event filtering
- US 01.05.05 – Lottery guideline  

---

### 👤 hongche4
**Started:**
- US 01.02.03 – History support
- US 01.04.01 – Lottery win notification  

---

### 👤 Hudson-Jia
**Started:**
- US 02.02.01 – View waiting list
- US 02.06.02 – Cancelled entrants  

---

### 👤 EricDing0626
**Started:**
- US 02.07.02 – Notify selected entrants  

---

### 👤 kisaak
**Started:**
- US 03.08.01 – Notification logs
- US 03.10.01 – Remove comments
- US 03.04.01 – Browse events  

---

### ⚠️ Challenges
- Firestore schema mismatch with old data
- UI breaking after refactor
- Notification system inconsistencies

---

## 🔹 Week 12 (March 23 – March 27) — Integration Phase

### 👤 kisaak
**Finished:**
- US 03.08.01
- US 03.10.01
- US 03.04.01  

**Started:**
- US 03.09.01 – Admin multi-role
- US 02.01.03 – Private event invite  

---

### 👤 AKzmzggg
**Finished:**
- US 01.04.03 – Notification opt-out  

---

### 👤 csbaobao
**Finished:**
- US 01.01.04
- US 01.05.05  

---

### 👤 hongche4
**Finished:**
- US 01.02.03
- US 01.04.01  

---

### 👤 Hudson-Jia
**Finished:**
- US 02.02.01
- US 02.06.02  

**Started:**
- US 02.06.03 – Final enrolled list
- US 02.06.04 – Cancel unconfirmed  

---

### 👤 EricDing0626
**Finished:**
- US 02.07.02  

**Started:**
- US 02.07.01 – Notify waiting list
- US 02.07.03 – Notify cancelled  

---

## 🔹 Week 13 (March 30 – April 3) — Finalization

### 👤 kisaak
- UML diagram
- Bug fixing
- System refinement  

---

### 👤 AKzmzggg
- Finalized notification preference system  

---

### 👤 csbaobao
**Finished:**
- US 01.01.05 – Keyword search
- US 01.01.06 – Search + filter  

---

### 👤 hongche4
- UI polishing (event list & history)  

---

### 👤 Hudson-Jia
**Finished:**
- US 02.06.03
- US 02.06.04  

---

### 👤 EricDing0626
**Finished:**
- US 02.07.01
- US 02.07.03  

---

## 🔹 Commenting System (Final Integration)

### 👤 hongche4
- US 01.08.01 – Post comment  
- US 01.08.02 – View comments  

---

### 👤 csbaobao
- Implemented comment thread system
  - Reply to comments
  - Thread hierarchy (`threadLevel`, `parentCommentId`)

---

### 👤 AKzmzggg
- Implemented reaction system
  - Add/remove reactions
  - Independent per user
  - Real-time updates  

---

### 👤 EricDing0626
- US 02.08.01 – Organizer delete comments  
- US 02.08.02 – Organizer comment  

---

### 👤 Hudson-Jia
- Integrated admin moderation (US 03.10.01)
- Ensured consistency after deletion  

---

## 🔹 Overall Outcome

### ✅ Completed Systems
- Entrant system (profile, waiting list, history)
- Organizer system (event lifecycle, lottery, notifications)
- Admin system (moderation, logs)
- Notification system (multi-type + action-based)
- Comment system (thread + reaction + moderation)

---

### ⚠️ Key Challenges
- Firestore schema refactor impact
- UI consistency after redesign
- Notification state synchronization
- Multi-role system complexity (entrant / organizer / admin)
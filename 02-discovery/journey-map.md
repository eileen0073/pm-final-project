# Future-State Journey Map: RouteLogic Velocity

**Persona:** Delivery driver who completes and records many stops a day.
**Goal:** Finish each stop quickly without fighting the app.
**Strategy:** Reclaim operational simplicity by stripping away legacy noise and ensuring the tool is the fastest for everyday work.

## Timeline

```mermaid
flowchart LR
    S1["1. Start shift<br/>One-tap Start Route"] --> S2["2. On the road<br/>Route works offline"]
    S2 --> S3["3. At the doorstep<br/>One-tap delivered"]
    S3 --> S4["4. Exceptions<br/>Report from stop"]
    P1["Was: buried button"] -.- S1
    P2["Was: paper backups"] -.- S2
    P3["Was: 3 screens"] -.- S3
    P4["Was: hidden menu"] -.- S4
```

## Stages

### 1. Start shift
- **User Action:** Taps "Start Route" on a simplified home screen → route begins in one tap.
- **Internal State:** Feels ready, not frustrated → starts the day without hunting through menus.
- **Pain Point Addressed:** "Start Route," used 30 times a day, is buried 2–3 levels deep (UXR-11, BUG-2079).

### 2. On the road
- **User Action:** Opens the stop list without signal → the full route stays available offline.
- **Internal State:** Feels calm in no-signal areas → no need for screenshots or paper backups.
- **Pain Point Addressed:** The route goes blank offline (UXR-06, BUG-2050); 5 of 7 drivers keep paper backups (UXR-12).

### 3. At the doorstep
- **User Action:** One tap marks a stop delivered, and the photo uploads automatically → done, package still in hand.
- **Internal State:** Feels in control → trusts that the delivery and photo were recorded.
- **Pain Point Addressed:** 3 taps across 3 screens (UXR-01, BUG-2055); photo uploads fail silently (UXR-07, BUG-2061).

### 4. Exceptions
- **User Action:** Reports a failed delivery from the same stop screen → no digging through menus.
- **Internal State:** Feels supported → no need to text or call the dispatcher.
- **Pain Point Addressed:** A new driver can't find "report a failed delivery" (UXR-08, BUG-2090).

## Competitive Advantages Over the Manual Workaround
1. **One record instead of three:** deliveries are logged in RouteLogic → no scattered texts, paper or screenshots.
2. **Faster at the door:** one tap → quicker than typing a text to the dispatcher.
3. **Works without signal:** the offline route stays live → screenshots and paper can't update.

## Assumptions and Dependencies
- The features (one-tap actions, offline stop list, automatic photo upload, reporting from the stop screen) are proposed solutions, not findings from the research.
- Internal states are assumed; the research records complaints, not how drivers would feel after the change.
- Advantage 1 depends on also fixing the 20–60 minute dispatcher dashboard delay (BUG-2072).

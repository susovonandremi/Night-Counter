# 01 — Game Specification (Night Counter MVP)

## 1. Core Concept & Design Pillars
- **Genre:** 16+ First-Person / Fixed-Camera Night-Shift Pawn Shop Thriller + Morning Restoration Loop.
- **Mode:** Single-player for v1.0 (architected as a self-contained `ShopInstance` for future v2.0 multiplayer).
- **Lore Policy:** Strictly mechanics-first. All item descriptions, owner notes, and customer lines in MVP are swappable placeholder strings inside data tables. Do NOT hardcode story branches or lore flags into game logic.
- **Run Structure:** Structured **7-Night Work Week** (NOT an endless tycoon grind). Surviving Morning 7 concludes the run with a ranked evaluation and ending screen.

## 2. Core Gameplay Loop
### Phase A: Night Shift (Risk, Inspection & Tension)
1. Customers arrive sequentially at the bulletproof glass window (2 on Night 1; 4 to 5 on Nights 2 to 7).
2. Each customer presents 1 unverified item on the drop tray with an asking price.
3. Player inspects the item using available counter tools (`Scale`, `UV Light`, `Camera Zoom`, `Truth Mint`).
4. Player negotiates via **3-Button Risk Haggle** (`Accept`, `Lowball -20%`, `Hardball -40%`, or `Reject`).
   - Customers have a `Patience` meter (default 3 pips).
   - Pushing too hard drops patience. At 0 patience, normal customers walk out; hostile/twist customers trigger a threat event.
5. Bought items move to the **Back Vault Shelf** (max 4 slots in MVP) until 6:00 AM.
6. Cursed/anomalous items sitting on the Back Vault Shelf raise the **Haunt Meter** and trigger shop anomalies (`Flicker`, `Knock`, `ShutterCheck`) until dawn.

### Phase B: Morning Shift (Crack & Restore Workbench)
1. Shop lighting switches to daylight. Player restores each item currently on the Back Vault Shelf on the **Workbench**.
2. Each item runs a snappy 10-second tactile mini-game:
   - **Step 1 — Scrub:** Wipe grime/rust patches on the UI overlay.
   - **Step 2 — Crack / Timing Ring:** Hit a precision timing ring to unlock/grade the item.
   - **Step 3 — Grade Stamp & Secret Drop:** Server grades the item and rolls for a Hidden Compartment bonus.
3. Player chooses to **Sell** restored items for cash or **Hold** them on the shelf overnight (holding anomalies raises risk/reward).
4. Player pays the Owner's **Daily Cut** and clicks **Start Next Night**.

## 3. Progressive 3-Night Onboarding (Anti-Drop-Off)
- **Night 1:** Only `Scale`, `Buy / Reject`, and `Morning Scrub` active. 2 scripted/pool customers (1 Honest Regular, 1 Counterfeiter). Daily Cut = `$0`.
- **Night 2:** Unlocks `UV Light`, Cursed items, and basic `Flicker` haunt behavior.
- **Night 3+:** Unlocks `Camera Zoom` (Loupe), `Truth Mints`, `Steel Shutter`, and `Mimic` customers.

## 4. Audited Economy & Anti-Softlock Rules
- **Starting Cash:** `$150`
- **Starting Consumables:** `UV Batteries: 3`, `Truth Mints: 2`, `Ward Seals: 1`
- **7-Night Owner Daily Cut Curve:**
  - Night 1: `$0`
  - Night 2: `$100`
  - Night 3: `$220`
  - Night 4: `$380`
  - Night 5: `$600`
  - Night 6: `$900`
  - Night 7: `$1,300`
- **Restoration Grade Multipliers (Applied to Item Base Value):**
  - `Scrap` (Score 0.00 to 0.39): `0.8x`
  - `Clean` (Score 0.40 to 0.69): `1.25x`
  - `Mint` (Score 0.70 to 0.89): `1.75x`
  - `Pristine` (Score 0.90 to 1.00): `2.25x`
- **Hidden Compartment Drop Rate:** `25%` chance on `Mint` or `Pristine` restore. Prioritizes scarce Night consumables (`+1 UV Battery`, `+1 Truth Mint`, `+1 Ward Seal`) or modest bonus cash (`+$40`).
- **Debt Strikes:** Failing to pay the Daily Cut adds `+1 Strike`. Reaching `3 Strikes` ends the run (`Ending_Fired`).
- **Anti-Softlock Floor:** If at the end of Morning Shift the player has less than `$40` cash AND `0` items on the shelf, grant a `$50` Register Float + 1 free safe Backlog Item automatically.
# 03 — MVP Starter Data & 4-Sprint Build Plan

## 1. MVP Starter Dataset (6 Items)
All items are data rows in `ItemDatabase.luau` using 5 reusable `AnomalyType` flags (`None`, `Flicker`, `Whisper`, `ScaleGlitch`, `Knock`).

| ItemId | DisplayName | BaseValue | AskingRange | ExpectedWeight | ActualWeight | Flags | UVReveal | ZoomClue | AnomalyType | SecretDrop |
|---|---|---|---|---|---|---|---|---|---|---|
| `silver_locket` | Silver Locket | 60 | 45-65 | 1.2 | 1.2 | Safe | Clean | Intact clasp | `None` | `Cash_40` |
| `brass_lighter` | Brass Lighter | 55 | 40-60 | 1.5 | 1.5 | Safe | Clean | Scratched date | `None` | `UVBattery_1` |
| `fools_gold_ring` | Gold Signet Ring | 20 | 110-150 | 2.0 | 0.8 | `IsFake=true` | Clean | Glue seam | `None` | `None` |
| `dye_watch` | Luxury Watch | 140 | 95-120 | 1.8 | 1.8 | `IsStolen=true` | Blue dye stain | Filed serial | `None` | `CleansStolen` |
| `backward_watch` | Pocket Watch | 220 | 70-100 | 1.6 | 1.6 | `IsAnomaly=true` | Cold violet glow | Reverse gears | `Flicker` | `WardSeal_1` |
| `locked_tin` | Locked Tin Box | 130 | 75-95 | 3.0 | 3.0 | `IsLocked=true` | Blocked | Rusted latch | `Knock` | `Cash_120_Or_Scare` |

## 2. MVP Starter Customers (4 Archetypes)
All customers are data rows in `CustomerDatabase.luau` using greybox rig color presets for MVP.

| CustomerId | DisplayName | Archetype | Patience | AllowedItemPool | TruthMintLine (Placeholder) | TwistRule |
|---|---|---|---|---|---|---|
| `cust_regular` | Local Customer | `Regular` | 3 | `silver_locket`, `brass_lighter`, `locked_tin` | "[Truth] Honest seller—drops price 20%." | Fair haggle |
| `cust_hustler` | Smooth Talker | `Hustler` | 3 | `fools_gold_ring`, `dye_watch` | "[Truth] Admits item is fake/hot." | Overprices fakes |
| `cust_dumper` | Nervous Stranger | `CurseDumper` | 2 | `backward_watch`, `locked_tin` | "[Truth] Begs you to take it off their hands." | Cheap anomalies |
| `cust_mimic` | Wrong Regular | `Mimic` | 2 | Copies `cust_regular` look | "[REFUSES MINT — LOUD CRUNCH]" | `IsMimic=true`; UV shows no reflection; requires **Shutter Slam** |

## 3. The 4-Sprint Build Plan (STOP & PLAYTEST AFTER EACH SPRINT)

### Sprint 1 — Foundation, Greybox Shop & Camera Rig
- Build `Constants.luau`, `Types.luau`, `ItemDatabase.luau`, `CustomerDatabase.luau`.
- Generate `Workspace/Shop_1` greybox structure, all 5 `CameraNodes`, `InteractPoints`, `ShutterDoor`, and `ShopLamp`.
- Build `Bootstrap.server.luau` (auto-creates `ReplicatedStorage/Remotes`) and `CameraController.luau` with a clean minimal station switcher HUD (`Counter`, `Tray`, `Zoom`, `Shelf`, `Workbench`).
- **Playtest Gate 1:** Press Play in Studio. Zero Output errors. Camera smoothly tweens between all 5 nodes on click/tap.

### Sprint 2 — Night Shift Core Loop
- Build `ShopInstance.luau`, `ShiftController.luau`, `CustomerSystem.luau`, and `NightHUDController.luau`.
- Implement Night 1 customer spawning, item spawning on `TraySlot`, `Scale` and `UV` inspection readouts, 3-Button Haggle (`Accept`, `Lowball`, `Hardball`, `Reject`), and moving bought items onto `ShelfSlots`.
- **Playtest Gate 2:** Press Play. Inspect 2 customers, catch the fake ring on the Scale, haggle, buy 1 item onto the shelf, and transition cleanly to Morning Phase.

### Sprint 3 — Morning Crack & Restore Workbench + Economy
- Build `RestorationSystem.luau`, `WorkbenchController.luau`, and `AtmosphereController.luau` (Night/Morning lighting swap).
- Implement client-side 60 FPS Scrub patches + Timing Ring -> single `SubmitRestore` server call -> Grade Stamp + Secret Drop + Sell/Hold + Owner Daily Cut + Anti-Softlock + 7-Night Run End screen.
- **Playtest Gate 3:** Play 3 full Night -> Morning cycles. Verify cash math, grade multipliers, Daily Cut strikes, and anti-softlock floor.

### Sprint 4 — Fear Factor, Truth Mints, Mimic & Steel Shutter
- Build `HauntSystem.luau` (HauntMeter tick from anomalous shelf items, `Flicker`, `Knock`, `ToggleLamp` calm-down).
- Enable `TruthMint` consumable logic, `cust_mimic` disguise spawning on Night 3+, and `ShutterDoor` slam defense.
- **Playtest Gate 4:** Complete a full playable run with real tension, Mimic detection, and zero soft-locks.
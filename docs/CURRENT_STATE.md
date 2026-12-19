# Night Counter — Current State (Sprints 1–6 Complete)

## 1. Persisted Edit-Mode World (`Workspace/` & `Lighting/`)
- **`Workspace/Shop_1`** (Corner Storefront, `X = -13..+13, Y = 0..14, Z = -12..+12`):
  - `Structure/`: Interior shell, hidden `ShopSpawn` (default `Workspace.SpawnLocation` removed), counter + recessed drop tray + `BulletproofGlass` (`Z = -4.0..-4.4`), 4-slot Back Vault Shelf (`Slot_1..4` left-to-right), Restoration Workbench, exterior `NIGHT COUNTER PAWN` sign.
  - `InteractPoints/`: `CustomerSpawn` `(0,0.1,-10.5)`, `CustomerStand` `(0,0.1,-6.8)`, `TraySlot`, `ScaleSlot`, `ShelfSlots/Slot_1..4`, `ShutterDoor`, `ShopSign/StartNextNightPrompt`, interactive `FrontDoor/FrontDoorPrompt` (`X = +13.5, Z = +1..+7`), plus `CounterPrompt`, `TrayPrompt`, `ShelfPrompt`, `WorkbenchPrompt`.
  - `CameraNodes/`: `Cam_Counter`, `Cam_Tray`, `Cam_TrayZoom`, `Cam_Shelf`, `Cam_Workbench`.
  - `LightingZones/ShopLamp` (`PointLight`).
- **`Workspace/TownStreet`** (North-South Block, `Z = -38..+46`; unobstructed dark `-Z` side alley `Z < -12.5`):
  - `RoadAndSidewalks/`: `WestSidewalk` (`X = 13..20`), wet `AsphaltStreet` (`X = 20..42`), `EastSidewalk` (`X = 42..49`), `SideAlleyGround` (`X = -18..13, Z = -38..-12.5`).
  - `NeighborBuildings/`: Shuttered brick storefronts (`WestBuilding_South`, `EastBuilding_North`, `EastBuilding_South`).
  - `StreetLamps/`: 3 sodium lamps at `(19.5,0,-10)`, `(19.5,0,20)`, `(42.5,0,4)`.
  - `BoundaryBarriers/`: Iron roadblocks + invisible blockers at `Z = -38`, `Z = +46`, `X = -18`, and building gaps.
  - **`SupplyStore`** (`X = 49..65, Z = 6..30`, facing `-X`): Recessed service hatch at `(49, y, 18)` with movable `ShutterDoor` (opens in Morning, seals at Night), security bars, frosted glass, ledge, `InteriorLamp` (`SupplyInteriorLight`), eerie shadowy vendor silhouette, `Cam_SupplyWindow` `(44,5.2,18)`, and `SupplyPromptAnchor/SupplyWindowPrompt`.
- **`Lighting/`**: Persisted `NightCounterAtmosphere`, `NightCounterColor`, and `NightCounterBloom`.

## 2. Script Hierarchy
- **ReplicatedStorage/Shared/**: `Constants` (14 Remotes, Economy curve, `Supplies`, `SupplyVendorLines`, `Grades`, `SoundIds`), `Types`, `ItemDatabase` (6 items), `CustomerDatabase` (4 archetypes).
- **ServerScriptService/Core/**:
  - `Bootstrap`: Binds directly to Edit-Mode `Shop_1` & `TownStreet` (never overwrites geometry), auto-creates `Remotes`, wires `FrontDoorPrompt`, `StartNextNightPrompt`, all RemoteEvents, and 1s `HauntSystem.Tick`.
  - `ShopInstance` & `ShiftController`: Per-player OOP state + 7-Night state machine syncing `StartNextNightPrompt` and `SupplyStore` shutter/light/prompt.
- **ServerScriptService/Systems/**: `CustomerSystem` (haggle, Scale/UV/TruthMint, randomized Mimic, Shutter), `RestorationSystem` (grading + `OvernightGreedBonus`, Sell/Hold, Morning-only `HandleBuySupply`), `HauntSystem`.
- **StarterPlayerScripts/**:
  - `ClientInit`: Boots all 6 controllers (`CameraController`, `NightHUDController`, `AtmosphereController`, `WorkbenchController`, `SupplyWindowController`, `SoundController`).
  - `CameraController`: Hybrid Free-Roam + Workstation Mode + `FocusTargetPart` for `Cam_SupplyWindow`, character hiding & `Modal = true`.
  - `WorkbenchController`: Pure Shelf Item restoration (Supplies tab removed), `Overnight Greed Bonus` header, Scrub + Timing Ring, Sell/Hold, `RunEnded` modal.
  - `SupplyWindowController`: Morning-only dark-noir Supply Window panel at `Cam_SupplyWindow` with rotating vendor lines, 5 supplies/upgrades, and Night rattle toast.
  - `AtmosphereController`: Tweens eerie foggy Night vs misty early-dawn Morning lighting + Night-Street Dread check (`>20` studs outdoors at Night).
  - `SoundController`: Silent-safe modular audio framework (`Constants.SoundIds` ready for Sprint 7 asset IDs).

## 3. Economy & Progression Summary
- **Start:** `$150`, `UV: 3`, `TruthMint: 2`, `WardSeal: 1`, `MaxShelfSlots: 4`, `MaxNights: 7`, `MaxStrikes: 3`.
- **Daily Cut & Pacing:** N1 `$0` (2) → N2 `$100` (3) → N3 `$180` (3) → N4 `$280` (4) → N5 `$400` (4) → N6 `$550` (4) → N7 `$750` (5). `Ending_MasterAppraiser` at `Cash >= $1,200`.
- **Anti-Softlock:** `< $40` cash & `0` shelf items entering next Night grants `+$50` + free `silver_locket`.
- **In-Memory Only:** Zero `DataStoreService` calls yet; `Constants.SoundIds` awaiting Sprint 7 audio IDs.

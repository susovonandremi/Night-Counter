# Night Counter — Current State (Sprints 1–6.5 Complete)

## 1. Persisted Edit-Mode World (`Workspace/` & `Lighting/`)
- **`Workspace/Shop_1`** (Corner Storefront, `X = -13..+13, Y = 0..14, Z = -12..+12`):
  - `Structure/`: Interior shell, hidden `ShopSpawn`, counter + recessed drop tray + `BulletproofGlass` (`Z = -4.0..-4.4`), 4-slot Back Vault Shelf (`Slot_1..4` left-to-right), Restoration Workbench, exterior `NIGHT COUNTER PAWN` sign, glass-framed Customer Entrance (`X = 13.5, Z = -10.5..-6.5, Y = 0..8.5`) with glowing `PAWN • OPEN` sign.
  - `InteractPoints/`: `CustomerDoor` (auto-swings for NPCs), `StreetSpawn_North` `(16.5,0.1,-26)`, `StreetSpawn_South` `(16.5,0.1,22)`, `StreetEntry` `(16.5,0.1,-8.5)`, `LobbyEntry` `(10,0.1,-8.5)`, `CustomerStand` `(0,0.1,-6.8)`, `TraySlot`, `ScaleSlot`, `ShelfSlots/Slot_1..4`, `ShutterDoor`, `ShopSign/StartNextNightPrompt`, interactive staff `FrontDoor/FrontDoorPrompt` (`X = 13.5, Z = 1..7`), plus station prompts.
  - `CameraNodes/`: `Cam_Counter`, `Cam_Tray`, `Cam_TrayZoom`, `Cam_Shelf`, `Cam_Workbench`.
  - `LightingZones/ShopLamp` (`PointLight`).
- **`Workspace/TownStreet`** (Open-Corner Intersection & North-South Block):
  - `RoadAndSidewalks/`: `WestSidewalk` (`X = 13..20`), wet `AsphaltStreet` (`X = 20..42`), `EastSidewalk` (`X = 42..49`).
  - `NeighborBuildings/`: `WestBuilding_South` snapped flush to `Shop_1` (`Z = 12.5..44`), `EastBuilding_North`, `EastBuilding_South`.
  - `FogStreetExtensions/`: Open `-Z` corner sidewalk & cross-street intersection (`X = -54..20, Z = -38..-12.5`) plus ~36-stud fogged road, sidewalk, and silhouette building extensions past North (`Z = -74..-38`), South (`Z = 46..82`), and West (`X = -54..-18`).
  - `StreetLamps/`: 3 main sodium lamps + corner cross-street lamp + 3 distant fog lamps.
  - `BoundaryBarriers/`: Low striped roadwork sawhorses & traffic cones paired with invisible collidable borders at `Z = -38`, `Z = +46`, `X = -18`, and side gaps.
  - **`SupplyStore`** (`X = 49..65, Z = 6..30`, facing `-X`): Morning-only recessed service hatch at `(49, y, 18)` with `ShutterDoor`, bars, frosted glass, `InteriorLamp`, vendor silhouette, `Cam_SupplyWindow`, and `SupplyWindowPrompt`.
- **`Lighting/`**: Persisted `NightCounterAtmosphere`, `NightCounterColor`, and `NightCounterBloom`.

## 2. Script Hierarchy
- **ReplicatedStorage/Shared/**: `Constants` (14 Remotes, Economy curve, `Supplies`, `SupplyVendorLines`, `Grades`, `SoundIds`), `Types`, `ItemDatabase` (6 items), `CustomerDatabase` (4 archetypes).
- **ServerScriptService/Core/**:
  - `Bootstrap`: Binds directly to Edit-Mode `Shop_1` & `TownStreet`, auto-creates `Remotes`, wires `FrontDoorPrompt`, `StartNextNightPrompt`, all RemoteEvents, and 1s `HauntSystem.Tick`.
  - `ShopInstance` & `ShiftController`: Per-player OOP state + 7-Night state machine syncing `StartNextNightPrompt` and `SupplyStore` shutter/light/prompt.
- **ServerScriptService/Systems/**:
  - `CustomerSystem`: Multi-waypoint street arrival (`StreetSpawn_North/South -> StreetEntry -> CustomerDoor -> LobbyEntry -> CustomerStand` facing `+Z`, ~3.4s) and street fog exit, plus Scale/UV/TruthMint, 3-Button Haggle, randomized Mimic, Shutter.
  - `RestorationSystem` (grading + `OvernightGreedBonus`, Sell/Hold, Morning-only `HandleBuySupply`), `HauntSystem`.
- **StarterPlayerScripts/**: `ClientInit`, `CameraController`, `NightHUDController`, `WorkbenchController` (pure restoration), `SupplyWindowController` (Morning-only hatch UI), `AtmosphereController` (Night/Morning presets + Night-Street Dread), `SoundController` (silent-safe placeholder IDs awaiting Sprint 7).

## 3. Economy & Progression Summary
- **Start:** `$150`, `UV: 3`, `TruthMint: 2`, `WardSeal: 1`, `MaxShelfSlots: 4`, `MaxNights: 7`, `MaxStrikes: 3`.
- **Daily Cut & Pacing:** N1 `$0` (2) → N2 `$100` (3) → N3 `$180` (3) → N4 `$280` (4) → N5 `$400` (4) → N6 `$550` (4) → N7 `$750` (5). `Ending_MasterAppraiser` at `Cash >= $1,200`.
- **Anti-Softlock:** `< $40` cash & `0` shelf items entering next Night grants `+$50` + free `silver_locket`.
- **In-Memory Only:** Zero `DataStoreService` calls yet; `Constants.SoundIds` awaiting Sprint 7 audio IDs.

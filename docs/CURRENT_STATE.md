# Night Counter — Current State (v1.0 Engine & World Build Complete — Sprints 1–9B)

## 1. Persisted Edit-Mode World (`Workspace/` & `Lighting/`)
- **`Workspace/Shop_1`** (Corner Storefront, `X = -13..+13, Y = 0..14, Z = -12..+12`):
  - `Structure/`: Aged wood floor & dark plaster interior, desaturated brick facade, hidden `ShopSpawn`, counter + drop tray + `BulletproofGlass` (`Z = -4.0..-4.4`), `CounterAccentStrip` (`SpotLight`), 4-slot Back Vault Shelf (`Slot_1..4` left-to-right), Restoration Workbench with focused `WorkbenchSpot`, physical **`CassetteDeck`** prop (`DeckBody` + blinking amber `CassetteLED`), exterior `NIGHT COUNTER PAWN` & glowing `PAWN • OPEN` signs.
  - `InteractPoints/`: Auto-swinging `CustomerDoor`, street waypoints (`StreetSpawn_North/South`, `StreetEntry`, `LobbyEntry`), `CustomerStand`, `TraySlot`, `ScaleSlot`, `WorkbenchItemAnchor` `(-11.1, 3.5, 3.0)`, `ShelfSlots/Slot_1..4`, `ShutterDoor`, `ShopSign/StartNextNightPrompt`, staff `FrontDoor/FrontDoorPrompt`, and station prompts.
  - `CameraNodes/`: `Cam_Counter`, `Cam_Tray`, `Cam_TrayZoom`, `Cam_Shelf`, `Cam_Workbench`. `LightingZones/ShopLamp`.
- **`Workspace/TownStreet`**: Varied dark-noir brick/slate facades, architectural sills & awnings, wet-asphalt reflection puddles under 3 main sodium streetlamps, dumpsters, curb storm drains, open `-Z` corner intersection, low roadwork barricades + invisible borders, ~36-stud fogged street extensions, and tall dark horizon skyline silhouettes + amber fog glow points (`NoirStreetPolish`).
  - **`SupplyStore`** (`X = 49..65, Z = 6..30`, facing `-X`): Morning-only recessed service hatch with movable `ShutterDoor`, hanging `SUPPLIES` street sign, `InteriorLamp`, vendor silhouette, `Cam_SupplyWindow`, and `SupplyWindowPrompt`.
- **`Lighting/`**: Persisted `NightCounterAtmosphere`, `NightCounterColor`, and `NightCounterBloom`.

## 2. Script Hierarchy & Systems (v1.0 Complete)
- **ReplicatedStorage/Assets/**: `Items/` and `Customers/` drop-in custom mesh override folders.
- **ReplicatedStorage/Shared/**:
  - `AssetFactory`: 32 procedural multi-part 3D item Models (7 families) + 12 distinct dark-noir 3D customer outfits (all `Anchored = true, CanCollide = false`; Mimics always wear their disguise outfit).
  - `Constants`: 16 Remotes, rebalanced 7-Night Economy curve, `Supplies`, `SupplyVendorLines`, `MorningCassettes[1..7]`, `Grades`, 23 `SoundIds` + `SoundConfig`.
  - `Types`, `ItemDatabase` (32 items across 4 Tiers w/ `MicroStory`), `CustomerDatabase` (12 archetypes: 4 Regulars, 5 Twist/Hostile, 3 Rare VIPs).
- **ServerScriptService/Core/**: `Bootstrap` (Edit-Mode binding, 16 remotes, `SaveSystem.Load`/`Cleanup`, 1s `HauntSystem.Tick`), `ShopInstance`, `ShiftController`.
- **ServerScriptService/Systems/**: `CustomerSystem` (multi-waypoint 3D NPC pathing, 3s Hostile Shutter Threat, Officer Dale fine, Midnight Inspector audit, Madam Vesper `2.2x` Night sale, Artie 50/50 Cameo), `RestorationSystem`, `HauntSystem`, `SaveSystem` (`pcall`-guarded DataStore + silent local fallback).
- **StarterPlayerScripts/**:
  - `ClientInit`: Boots all 7 controllers.
  - `WorkbenchController`: True 3D Physical Desk (slim Left Dock & Right Appraisal Card, 3D rotation, 12 3D grime blotches + 3D dust bursts, diegetic brass dial + hop/lid-pop, clickable 3D Secret Stash).
  - `SoundController`: **3D Positional Spatial Audio** on world Parts (`CustomerDoor`, `ShutterDoor`, `BulletproofGlass`, `ShopLamp`, `SupplyStore/ShutterDoor`, `CassetteDeck`) + 2D tactile/ambient crossfades & Mute toggle.
  - `CameraController`, `NightHUDController` (Top Bar + Mute + Artie Morning Cassettes + blinking `CassetteLED` + Vesper/Hostile HUD), `SupplyWindowController` (Morning-only hatch + `SupplyRattle`), `LedgerController` (`[Ledger X/32]`), `AtmosphereController`.

## 3. Launch Checklist
- Paste verified `rbxassetid://` audio/voice IDs into `Constants.SoundIds` using `docs/AUDIO_ASSET_CHECKLIST.md`.
- Enable Studio API Services & publish Friends-Only test place using `docs/FRIEND_PLAYTEST_GUIDE.md`.

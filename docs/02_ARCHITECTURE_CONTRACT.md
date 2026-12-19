# 02 — Technical Architecture & Studio Contract

## 1. Strict Engineering Rules
- **Movement & Camera Model (Hybrid Free-Roam):** Player walks freely around the pawn shop and exterior town area by default (standard Roblox Humanoid movement). Interacting with a station (`ProximityPrompt` on Counter, Tray, Shelf, or Workbench) smoothly tweens the camera into that station's `CameraNode` and temporarily pauses movement. Clicking `Exit Station` (or pressing `Tab`/`Q`) restores normal camera and free walking.
- **Server Authority:** Server owns all state (Cash, Night, Strikes, Shelf, Charges, HauntMeter, Customer Truth Flags). Client is strictly visual/input.
- **Anti-Leak Rule:** `CustomerArrived` MUST NEVER send hidden truth flags (`IsFake`, `IsStolen`, `IsAnomaly`, `IsMimic`) to the client. Client only receives observable readouts via `InspectionResult`.
- **Single Source of Truth:** All Remote names, Phase enums, Economy constants, and Multipliers live in `ReplicatedStorage/Shared/Constants.luau`. Remotes are created dynamically by the server on boot from `Constants.luau` to eliminate naming typos.
- **In-Memory MVP:** Do NOT implement `DataStoreService` during Sprints 1 to 4 (prevents Studio unpublished-place permission errors).
- **Multiplayer-Ready Isolation:** All per-player shop state lives inside `ShopInstance.luau` (OOP class bound to a `Shop_1` model) so future multiplayer only requires cloning shop models and instantiating additional `ShopInstance` objects.
- **MVP Visual Rule:** Use clean, anchored Roblox primitive Parts (greybox blocks/cylinders + BillboardGui labels) for all rooms, items, and characters. Set `CanCollide = false` on decorative/item props.
- **Mobile + PC First:** Fixed-station `TweenService` camera transitions + tap/click UI buttons. Zero free-roam third-person camera collisions or PC-only hotkey dependencies.

## 2. Exact Roblox Studio Hierarchy
Workspace/
 └── Shop_1/
      ├── Structure/              -- Greybox walls, floor, counter, bulletproof glass
      ├── CameraNodes/            -- Anchored, CanCollide=false, Transparency=1 reference Parts
      │    ├── Cam_Counter        -- Facing window & customer
      │    ├── Cam_Tray           -- Top-down view of drop-box / inspection tray
      │    ├── Cam_TrayZoom       -- Macro close-up of item (replaces Loupe tool)
      │    ├── Cam_Shelf          -- Facing Back Vault Shelf
      │    └── Cam_Workbench      -- Top-down view of Morning Restoration bench
      ├── InteractPoints/
      │    ├── CustomerSpawn      -- Spawn point outside window
      │    ├── CustomerStand      -- Standing point behind bulletproof glass
      │    ├── TraySlot           -- Spawn CFrame for active inspection item
      │    ├── ScaleSlot          -- CFrame when item is placed on weight scale
      │    ├── ShelfSlots/        -- Slot_1, Slot_2, Slot_3, Slot_4
      │    └── ShutterDoor        -- Movable Part tweened down when slammed
      └── LightingZones/
           └── ShopLamp           -- Part containing PointLight for Flicker / ToggleLamp

ReplicatedStorage/
 ├── Shared/
 │    ├── Constants.luau          -- Enums, Remote names, Economy curve, Grade thresholds
 │    ├── Types.luau              -- Strict Luau types
 │    ├── ItemDatabase.luau       -- Pure data table (6 MVP items -> scales to 32+)
 │    └── CustomerDatabase.luau   -- Pure data table (4 MVP customers -> scales to 12+)
 └── Remotes/                     -- Auto-generated at server boot

ServerScriptService/
 ├── Core/
 │    ├── Bootstrap.server.luau   -- Generates Remotes, binds PlayerAdded -> ShopInstance
 │    ├── ShopInstance.luau       -- OOP state holder for 1 shop
 │    └── ShiftController.luau    -- State machine: Night -> Morning -> NightSummary -> RunEnd
 └── Systems/
      ├── CustomerSystem.luau     -- Queue spawning, 3-Button Haggle math, Inspection readouts, Shutter
      ├── RestorationSystem.luau  -- Validates client restore score, applies Grade/Drops, handles Sell/Hold
      └── HauntSystem.luau        -- Ticks HauntMeter from anomalous shelf items, fires Flicker/Knock/ShutterCheck

StarterPlayer/StarterPlayerScripts/
 ├── ClientInit.client.luau       -- Waits for Remotes, boots all client controllers
 └── Controllers/
      ├── CameraController.luau   -- Locks camera Scriptable, tweens smoothly between the 5 CameraNodes
      ├── NightHUDController.luau -- Station nav, Tools (Scale/UV/Zoom/Mint/Shutter/Lamp), 3-Button Haggle
      ├── WorkbenchController.luau-- Client-simulated 60 FPS Scrub + Timing Ring + Grade/Drop modal
      └── AtmosphereController.luau -- Swaps Night/Morning lighting presets, plays Flicker & Knock FX

## 3. Strict RemoteEvent Contract
### Client -> Server
- `RequestToolAction(actionType: "Scale" | "UV" | "TruthMint" | "Shutter" | "ToggleLamp")`
- `SubmitHaggle(offerType: "Accept" | "Lowball" | "Hardball" | "Reject")`
- `SubmitRestore(itemUid: string, scrubPct: number, timingAccuracy: number)`
  *(Client runs Scrub + Timing Ring locally at 60 FPS, then fires ONE SubmitRestore call. Server clamps both inputs 0..1.)*
- `RequestSellItem(itemUid: string)`
- `RequestHoldItem(itemUid: string)`
- `RequestStartNextNight()`

### Server -> Client
- `ShopStateSync(stateSnapshot)` -- Cash, Night, Phase, Strikes, ToolCharges, ShelfItems, HauntMeter, DailyCut
- `CustomerArrived(customerViewData)` -- DisplayName, AppearanceId, OpeningLine, AskingPrice, Patience, MaxPatience, ItemViewData
- `InspectionResult(toolType: string, payload: table)` -- ScaleWeight, UVRevealText, MintResponseLine, or ShutterOutcome
- `HauntEventTriggered(eventType: "Flicker" | "Knock" | "ShutterCheck")`
- `RestoreResult(itemUid: string, grade: string, finalValue: number, secretDrop: string?)`
- `RunEnded(endingData)` -- EndingId, FinalCash, NightsSurvived, ItemsRestored
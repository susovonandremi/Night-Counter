# 04 — UX, HUD & Interaction Specification

## 1. Two-Layer HUD Rule (Free-Roam Friendly)
- **Layer 1 — Always-On Top Bar (Minimal, Dark-Mode):**
  - Displays: `Night X/7` | `Phase (Night / Morning)` | `Cash: $XXX` | `Shelf: X/4` | `UV Batteries: X`.
  - When a customer is waiting at the window while the player is walking around, show a subtle pulsing status chip: `"Customer at Window"`.
- **Layer 2 — Station-Only Controls (Hidden while walking):**
  - Visible ONLY when focused on Counter/Tray/Zoom (`CameraController` workstation mode).
  - Sub-view switcher at bottom: `Window` | `Tray` | `Zoom` | `Exit [Q]`.
  - **Window View:** Shows Customer Name, Speech/Dialogue box, Asking Price, Patience Pips (`3/3`), and 3-Button Haggle (`Accept $X`, `Lowball -20%`, `Hardball -40%`, `Reject`).
  - **Tray / Zoom View:** Shows Inspection Tools (`Weigh on Scale`, `UV Light [Locked Night 1]`) and a crisp Readout Card showing Weight (`Actual vs Expected` once weighed) or UV/Zoom clues.

## 2. Visual Feedback Rules (MVP Greybox)
- **Customer Arrival:** Play a clear service-bell sound (or subtle visual flash) and tween the customer rig smoothly from `CustomerSpawn` to `CustomerStand`.
- **Item Movement:**
  - Spawn active item placeholder (color-coded Part + name label) at `TraySlot`.
  - Pressing `Weigh on Scale` tweens the item to `ScaleSlot` and displays the numeric weight readout; pressing again returns it to `TraySlot`.
  - Toggling `UV Light` shifts local tray lighting to violet/purple and displays the server-returned `UVReveal` readout (consumes 1 UV Battery per item inspected, never double-charges the same item).
  - Buying an item moves it onto the next open `ShelfSlots/Slot_1..4`. Rejecting or failed haggle despawns the item and walks the customer back to `CustomerSpawn`.

## 3. Anti-Leak & Server Authority UI Rule
- Client UI never calculates haggle acceptance or reads hidden `IsFake`/`IsStolen`/`IsAnomaly` flags. Client sends `SubmitHaggle` / `RequestToolAction` and renders strictly what `CustomerArrived`, `InspectionResult`, and `ShopStateSync` return.
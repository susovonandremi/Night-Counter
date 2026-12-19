# Night Counter — Audio Asset Checklist (v1.0)

**Where to paste IDs:** Open **`ReplicatedStorage/Shared/Constants`** in Roblox Studio and scroll to **`Constants.SoundIds`** (volume & pitch curves live right below it in **`Constants.SoundConfig`**).
Paste any verified `"rbxassetid://<ID>"` string into the matching key. Any key left as `""` stays cleanly silent with zero Output errors.

| Key (`Constants.SoundIds`) | Spatial Mode / Attached Part | Trigger Moment | Ideal Duration & Vibe | Loop |
|---|---|---|---|---|
| `BellDing` | **3D** → `Shop_1/InteractPoints/CustomerDoor` | New customer arrives at `CustomerStand` | 0.8–1.5s — Brassy pawn shop door/service bell | No |
| `ShutterSlam` | **3D** → `Shop_1/InteractPoints/ShutterDoor` | Slamming the Steel Shutter | 0.7–1.2s — Heavy industrial metal grate slam | No |
| `GlassKnock` | **3D** → `Shop_1/Structure/BulletproofGlass` | Haunt `Knock`, Mimic attack, Hostile glass bang | 0.5–1.0s — Deep knuckle raps on thick glass | No |
| `LightFlicker` | **3D** → `Shop_1/LightingZones/ShopLamp` | Haunt `Flicker` event when lamp flickers | 1.0–2.0s — Buzzing fluorescent ballast crackle | No |
| `SupplyRattle` | **3D** → `TownStreet/SupplyStore/ShutterDoor` | Rattling the closed Alley Supply Hatch at Night | 0.5–0.9s — Locked corrugated metal shutter rattle | No |
| `CassettePlay` | **3D** → `Shop_1/Structure/CassetteDeck/DeckBody` | Opening or replaying Artie's Morning Cassette | 0.4–0.7s — Mechanical tape deck clunk + hiss | No |
| `Cassette_1` .. `Cassette_7` | **3D** → `Shop_1/Structure/CassetteDeck/DeckBody` | Artie Vance's Morning Briefings (Nights 1–7) | 8–15s — Lo-fi cassette voiceovers matching `Constants.MorningCassettes[1..7]` | No |
| `ScaleClink` | **2D** (`SoundService`) | Weighing item on Scale OR locking Brass Dial | 0.3–0.6s — Crisp metallic clink / brass snap | No |
| `UVToggle` | **2D** (`SoundService`) | Activating UV Light inspection | 0.3–0.5s — Flashlight click + faint electrical hum | No |
| `MintCrunch` | **2D** (`SoundService`) | Offering a Truth Mint (eerie crunch on Mimics) | 0.4–0.8s — Dry candy crunch / unsettling bite | No |
| `ScrubPop` | **2D** (`SoundService`, pitch `0.86..1.20`) | Dissolving 3D grime blotches on Workbench | 0.1–0.25s — Soft dry brush scrape / dust pop | No |
| `GradeStamp` | **2D** (`SoundService`) | Rubber/ink Grade Stamp slamming onto card | 0.3–0.6s — Punchy paper thud + crisp stamp slam | No |
| `SecretDrop` | **2D** (`SoundService`) | Claiming the glowing 3D Secret Stash on desk | 0.8–1.4s — Brass latch pop + discovery chime | No |
| `CashRegister` | **2D** (`SoundService`) | Selling item, Madam Vesper sale, or Supply buy | 0.6–1.2s — Classic mechanical register ka-ching | No |
| `HostileAlarm` | **2D** (`SoundService`) | 3-second Hostile Shutter Threat (`HostileThreat`) | 1.5–3.0s — Urgent muted counter buzzer / sting | No |
| `AmbientNight` | **2D** (`SoundService`, 1.5s crossfade) | Active throughout `Phase == "Night"` | 30–90s seamless loop — Distant rain, low street hum | **Yes** |
| `AmbientMorning` | **2D** (`SoundService`, 1.5s crossfade) | Active throughout `Phase == "Morning"` | 30–90s seamless loop — Misty early-dawn ambience | **Yes** |

*Players can mute/unmute all audio anytime via the **`🔊 / 🔇`** button in the Layer 1 Top Bar.*

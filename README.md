# 🛡️ SKYGUARD — Defend the Village
![SKYGUARD](Skyguard_%20Defend.png)
### A single-file browser tower-defence game. No downloads. No installs. Just open and play.

[![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Audio](https://img.shields.io/badge/Audio-Web%20Audio%20API-blue.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)]()
[![Offline](https://img.shields.io/badge/works-offline-success.svg)]()
[![Campaigns](https://img.shields.io/badge/campaigns-50-red.svg)]()

---

## 🎮 What is this?

**SKYGUARD** is a complete air-defence / tower-defence game that runs entirely in your browser. It's a single HTML file — no servers, no dependencies, no build tools. Just download it, double-click, and you're defending Hollow Oak Village from pirate raids.

You are the commander of a frontier air-defence network. Pirates are launching missiles, fighters, drones, and ground troops at your village, your factories, and your gem mines. You must:

- 🚀 Intercept incoming missiles with 7 tiers of surface-to-air launchers
- ✈️ Launch fighter jets to destroy the pirate fort
- 🎖️ Deploy commandos, tanks, and hunter drones to fight ground invasions
- 🏭 Protect your factories and gem mines to keep your economy running
- ⏱️ Destroy the pirate fort before the campaign timer runs out

**50 campaigns. 150 waves. One village. One you.**

> 📖 **New here?** Every unit has a **collapsible visual reference card** below — click a `▸` to expand and see its symbol, cost, damage, what it can hit, and what can kill it.

---

## ✨ Features

### 🎯 7 Launcher Tiers
| Tier | Name | Cost | Range | Damage | Role |
|------|------|------|-------|--------|------|
| I | VSHORAD Scout | ◈ 180 | 175 | 1.5 | Close-in point defence |
| II | Iron Dome | ◈ 450 | 250 | 3.2 | Short-range balanced shield |
| III | Barak-8 | ◈ 850 | 330 | 5.8 | Medium-range multi-role |
| IV | Patriot | ◈ 1,100 | 420 | 9.2 | Long-range heavy punch |
| V | S-400 Triumf | ◈ 1,600 | 515 | 14 | Very long-range powerful |
| VI | THAAD | ◈ 2,200 | 615 | 21 | High-altitude precision |
| VII | S-500 Prometheus | ◈ 3,000 | 720 | 30 | Elite tier, maximum reach |

> **Balance note:** Launcher damage scales with campaign level, so even tier I launchers stay useful in late game.

### ✈️ Aircraft & Strike Support
- **Falcon Interceptor** (Wave 6+) — Fast multirole jet, 4 ground strikes + 6 air-to-air rounds
- **Sukhoi Strike Fighter** (Wave 9+) — Heavier fighter, 5 strikes + 9 air rounds
- **B-2 Stealth Bomber** (Wave 12+) — Devastating fortress strikes, 2 bombs
- **Strike Drone** (Wave 7+) — Reusable, engages ground troops
- **Paratrooper Assault** (Wave 9+) — Drops a ground squad near the fort
- **Attack Helicopter** (Wave 10+) — Armoured gunship with heavy rockets
- **Ballistic Missile** (Wave 12+) — One massive precision strike

> **Balance note:** Aircraft require at least 3 deployed launchers before purchase, preventing early-game rush exploits.

### 🎖️ Ground Operations
- **Field Commandos** (Campaign 3+) — 3-squad elite soldiers, cost ◈ 650
- **Hunter-killer Drone** (Campaign 2+) — Loitering anti-ground attack drone, ◈ 1,400
- **Field Engineer** (Campaign 2+) — Repairs damaged gem mines, ◈ 800
- **Spy Infiltration** (Campaign 2+) — 60% success / 25% nothing / 15% detected, ◈ 3,000
- **Leopard 2A6 Tank** (Campaign 5+) — 250 HP heavy armor, ◈ 4,000
- **M1A2 Abrams Tank** (Campaign 8+) — 350 HP, ◈ 6,000
- **Merkava Mk.4 Tank** (Campaign 12+) — 450 HP elite, ◈ 8,000

### 👾 Enemy Threats
- **Pirate Missiles** — Standard, Armoured (×1.8 HP), and Heavy (×3.0 HP) variants
- **Pirate Ground Troops** — Grunts, Rushers (fast), and Brutes (tanky, high damage)
- **Enemy Fighters** — Fire rockets at your jets and industry
- **Pirate Attack Drones** — Loiter and strafe your commandos and factories
- **Bazooka Troops** (Campaign 5+) — Anti-tank specialists with homing rockets
- **Pirate Fort & Factory** — Repair between waves; the source of all raids

### 🔊 Immersive Audio System
Every action has a distinct, procedurally-generated sound:
- **Bosun's whistle + drum cadence + "YES SIR!"** when commandos deploy
- **War drums + "SAVE OUR LAND"** when enemy ground troops invade
- **"FIRE!"** vocal before bazooka launches
- **"Rolling out"** when tanks deploy
- **"Cleared hot"** radio call for helicopter deployment
- **"On it!"** when engineers deploy
- Boot-up beeps for drone launches, stealth whispers for spies
- Master volume slider + dynamics compressor (no clipping, ever)
- Sound throttling prevents noise during rapid fire

### ⚙️ Balance Features (this is the BALANCED version)
- **Campaign clock** — 90 seconds per campaign. Destroy the fort or fail. Prevents turtling.
- **Economy rebalanced** — Income doesn't snowball to millions anymore
- **Spy fixed** — Positive expected value (was zero before)
- **Missile HP smoothed** — Gentler scaling keeps low-tier launchers viable
- **Aircraft lock** — Need 3+ launchers before buying jets
- **Bazooka threat** — Spawns based on campaign, not gated on player tanks

---

## 🛡️ Air Defense Systems — Visual Reference Cards

> Click any `▸` to expand. Symbols match what you see on the battlefield and in the shop.

<details>
<summary>⌁ <b>TIER I — VSHORAD Scout</b> &nbsp; <code>████░░░░░░░░░░░░</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ⌁  VSHORAD SCOUT                          TIER I  ████░░░░░░░░░░░░  │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 180        🎯 Range: 175 px       ⚡ Shot Cost: ◈ 7    │
│ 💥 Damage: 1.5 (ground) / 12 (air)    ⏱ Cooldown: 0.82 s            │
│ 🚀 Projectile Speed: 540 px/s       🎨 Trail: #d9e8a3 (lime)         │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate missiles (all variants)  •  Pirate fighters        │
│ ❌ CANNOT HIT: Ground troops • Factories • Fort • Gem mines           │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Cheap early-game point defence, overlapping coverage     │
│ ⚠️ WEAKNESS: Short range — place near expected missile flight paths   │
│ 🔄 UPGRADES TO: Iron Dome (Tier II) when budget allows                │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>◉ <b>TIER II — Iron Dome</b> &nbsp; <code>██████░░░░░░░░</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ◉  IRON DOME                              TIER II  ██████░░░░░░░░░  │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 450        🎯 Range: 250 px       ⚡ Shot Cost: ◈ 10   │
│ 💥 Damage: 3.2 (ground) / 18 (air)    ⏱ Cooldown: 1.00 s            │
│ 🚀 Projectile Speed: 610 px/s       🎨 Trail: #a8f0d9 (mint)         │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate missiles (all variants)  •  Pirate fighters        │
│ ❌ CANNOT HIT: Ground troops • Factories • Fort • Gem mines           │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: The workhorse mid-game shield — balanced range & cost    │
│ ⚠️ WEAKNESS: Still short reach; needs overlapping Tier III+ partner   │
│ 🔄 UPGRADES TO: Barak-8 (Tier III)                                    │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>⌖ <b>TIER III — Barak-8</b> &nbsp; <code>████████░░░░░░</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ⌖  BARAK-8                                TIER III  ████████░░░░░  │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 850        🎯 Range: 330 px       ⚡ Shot Cost: ◈ 14   │
│ 💥 Damage: 5.8 (ground) / 26 (air)    ⏱ Cooldown: 1.15 s            │
│ 🚀 Projectile Speed: 650 px/s       🎨 Trail: #9cddf1 (sky)          │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate missiles (all variants)  •  Pirate fighters        │
│ ❌ CANNOT HIT: Ground troops • Factories • Fort • Gem mines           │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: First "real" range — covers the mid-field approach       │
│ ⚠️ WEAKNESS: Cost ramps; pair with cheap Tier I/II for point defence  │
│ 🔄 UPGRADES TO: Patriot (Tier IV)                                     │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>✥ <b>TIER IV — Patriot</b> &nbsp; <code>██████████░░░░</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ✥  PATRIOT                                TIER IV  ██████████░░░░  │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 1,100      🎯 Range: 420 px       ⚡ Shot Cost: ◈ 18   │
│ 💥 Damage: 9.2 (ground) / 34 (air)    ⏱ Cooldown: 1.30 s            │
│ 🚀 Projectile Speed: 710 px/s       🎨 Trail: #f4d79a (amber)        │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate missiles (all variants)  •  Pirate fighters        │
│ ❌ CANNOT HIT: Ground troops • Factories • Fort • Gem mines           │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Long-range heavy punch — deletes armoured missiles       │
│ ⚠️ WEAKNESS: Expensive; needs economy to sustain shot costs           │
│ 🔄 UPGRADES TO: S-400 Triumf (Tier V)                                 │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>✧ <b>TIER V — S-400 Triumf</b> &nbsp; <code>████████████░░</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ✧  S-400 TRIUMF                           TIER V   ████████████░░░  │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 1,600      🎯 Range: 515 px       ⚡ Shot Cost: ◈ 24   │
│ 💥 Damage: 14 (ground) / 43 (air)     ⏱ Cooldown: 1.45 s            │
│ 🚀 Projectile Speed: 760 px/s       🎨 Trail: #e1b9f6 (violet)       │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate missiles (all variants)  •  Pirate fighters        │
│ ❌ CANNOT HIT: Ground troops • Factories • Fort • Gem mines           │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Very long reach — covers most of the map from one spot   │
│ ⚠️ WEAKNESS: Heavy shot cost; keep factories repaired for income      │
│ 🔄 UPGRADES TO: THAAD (Tier VI)                                       │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>⬡ <b>TIER VI — THAAD</b> &nbsp; <code>██████████████</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ⬡  THAAD                                  TIER VI  ██████████████░  │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 2,200      🎯 Range: 615 px       ⚡ Shot Cost: ◈ 32   │
│ 💥 Damage: 21 (ground) / 53 (air)     ⏱ Cooldown: 1.60 s            │
│ 🚀 Projectile Speed: 830 px/s       🎨 Trail: #ffc0a7 (coral)        │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate missiles (all variants)  •  Pirate fighters        │
│ ❌ CANNOT HIT: Ground troops • Factories • Fort • Gem mines           │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: High-altitude precision — shuts down heavy missile waves │
│ ⚠️ WEAKNESS: Priciest per shot; late-game economy required            │
│ 🔄 UPGRADES TO: S-500 Prometheus (Tier VII)                           │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>✺ <b>TIER VII — S-500 Prometheus</b> &nbsp; <code>████████████████</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ✺  S-500 PROMETHEUS                       TIER VII  ███████████████  │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 3,000      🎯 Range: 720 px       ⚡ Shot Cost: ◈ 42   │
│ 💥 Damage: 30 (ground) / 65 (air)     ⏱ Cooldown: 1.70 s            │
│ 🚀 Projectile Speed: 920 px/s       🎨 Trail: #fff0b4 (gold)         │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate missiles (all variants)  •  Pirate fighters        │
│ ❌ CANNOT HIT: Ground troops • Factories • Fort • Gem mines           │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Elite maximum reach — near-total air coverage            │
│ ⚠️ WEAKNESS: Huge cost; overkill vs early waves, dominant late game   │
│ 🔄 MAX TIER — no further upgrade                                      │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

---

## ✈️ Aircraft — Visual Reference Cards

> Max **5 aircraft** airborne at once. Aircraft require **3+ deployed launchers** before purchase.

<details>
<summary>✈ <b>Falcon Interceptor</b> &nbsp; <code>UNLOCK: Wave 6</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ✈  FALCON INTERCEPTOR                     UNLOCK: Wave 6            │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 3,200      💥 Ground Dmg: 8     🎯 Air Dmg: 30        │
│ 🚀 Speed: 250 px/s        🔫 Ammo: 4 ground / 6 air   ⛽ Refuel: 9 s  │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ROLE: Fast multirole — dogfights fighters AND strafes the fort     │
│ 🎯 COUNTERED BY: Pirate fighters • Fort AA • S-400+ launchers (friendly fire)│
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Fort-killing — destroys the fort in ~4 sorties (~79 s)   │
│ 💡 TIP: Recall before ammo runs dry; refuels automatically at airbase │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🛩 <b>Sukhoi Strike Fighter</b> &nbsp; <code>UNLOCK: Wave 9</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🛩  SUKHOI STRIKE FIGHTER                 UNLOCK: Wave 9            │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 5,600      💥 Ground Dmg: 13    🎯 Air Dmg: 42        │
│ 🚀 Speed: 225 px/s        🔫 Ammo: 5 ground / 9 air   ⛽ Refuel: 12 s │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ROLE: Heavy multirole — stronger strikes + superior dogfighting    │
│ 🎯 COUNTERED BY: Pirate fighters • Fort AA • High-tier launchers      │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Mid-late game fort pressure with air superiority         │
│ 💡 TIP: Slower than Falcon but hits far harder per pass               │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>◢ <b>B-2 Stealth Bomber</b> &nbsp; <code>UNLOCK: Wave 12</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ◢  B-2 STEALTH BOMBER                     UNLOCK: Wave 12           │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 9,200      💥 Ground Dmg: 30    🎯 Air Dmg: 12        │
│ 🚀 Speed: 165 px/s        🔫 Ammo: 2 ground / 2 air   ⛽ Refuel: 18 s │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ROLE: Slow, expensive, devastating fortress attacks                │
│ 🎯 COUNTERED BY: Pirate fighters • Fort AA (fragile air-to-air)       │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Crushing the fort fast — 2 bombs, massive damage         │
│ 💡 TIP: Escort with fighters; it cannot defend itself well in the air │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

---

## 🤖 Support Units — Visual Reference Cards

<details>
<summary>◉ <b>Strike Drone</b> &nbsp; <code>UNLOCK: Wave 7</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ ◉  STRIKE DRONE                           UNLOCK: Wave 7            │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 2,100      ❤️ HP: 55     💥 Damage: 5   ⏱ Interval: 2.0 s│
│ 🚀 Speed: 105 px/s        🎯 Auto-targets ground                     │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate troops • Pirate drones • Bazooka troops • Factories│
│ ❌ IGNORES: Missiles • Aircraft (air targets out of scope)            │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Reusable ground support — loiters until HP is depleted   │
│ 💡 TIP: Pair with commandos to hold the line during ground invasions  │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🪂 <b>Paratrooper Assault</b> &nbsp; <code>UNLOCK: Wave 9</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🪂  PARATROOPER ASSAULT                   UNLOCK: Wave 9            │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 3,900      ❤️ HP: 100    💥 Damage: 8   ⏱ Interval: 1.2 s│
│ 🚀 Speed: 42 px/s         🚚 Transport plane drops squad near fort    │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate troops • Factories • Fort (ground assault)         │
│ ❌ IGNORES: Missiles • Aircraft                                       │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Direct pressure on the fort from the ground              │
│ 💡 TIP: Deploy behind your launcher line for a safe drop zone         │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🚁 <b>Attack Helicopter</b> &nbsp; <code>UNLOCK: Wave 10</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🚁  ATTACK HELICOPTER                     UNLOCK: Wave 10           │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 5,200      ❤️ HP: 150    💥 Damage: 11  ⏱ Interval: 2.8 s│
│ 🚀 Speed: 78 px/s         🎯 Armoured gunship, heavy rockets          │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: Pirate troops • Drones • Factories • Fort                 │
│ ❌ IGNORES: Missiles • Aircraft                                       │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Slow, tanky approach with heavy rocket punch             │
│ 💡 TIP: High HP lets it soak ground fire while commandos advance      │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🚀 <b>Ballistic Missile</b> &nbsp; <code>UNLOCK: Wave 12</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🚀  BALLISTIC MISSILE                     UNLOCK: Wave 12           │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Purchase: ◈ 7,600      💥 Damage: 42   🚀 Speed: 510 px/s          │
│ ❤️ HP: 1 (single-use)     ⏱ Interval: 0 (one strike)                  │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ ENGAGES: One high-altitude precision strike — massive damage       │
│ ❌ IGNORES: Everything else (single-target, single-use)               │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Emergency fort damage or deleting a tough cluster        │
│ 💡 TIP: Save it for the campaign timer's final seconds                │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

---

## 🎖️ Ground Forces — Visual Reference Cards

> Ground invasions begin at **Campaign 3**. Commandos & hunter drones are your frontline.

<details>
<summary>👥 <b>Field Commandos</b> (3-squad) &nbsp; <code>UNLOCK: Campaign 3</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 👥  FIELD COMMANDOS (3-SQUAD)             UNLOCK: Campaign 3          │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Cost: ◈ 650     ❤️ HP: 70 each   💥 DPS: 6 (×3 = 18)              │
│ 🚀 Speed: 52 px/s  ⏱ Attack: 0.85 s  ⏳ Lifespan: 26 s (+2 s/campaign)│
├──────────────────────────────────────────────────────────────────────┤
│ ✅ DAMAGES: Pirate troops (all) • Pirate drones • Bazooka troops      │
│             Pirate factories • Pirate fort (slow)                     │
│ ❌ CANNOT HIT: Missiles • Aircraft                                    │
├──────────────────────────────────────────────────────────────────────┤
│ 🎯 COUNTERED BY: Pirate troops (melee) • Pirate drones • Bazookas     │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Most cost-efficient ground defence (~◈36 per DPS)        │
│ 💡 TIP: Deploy early in a ground wave — they march from the airbase   │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🚁 <b>Hunter-killer Drone</b> &nbsp; <code>UNLOCK: Campaign 2</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🚁  HUNTER-KILLER DRONE                   UNLOCK: Campaign 2        │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Cost: ◈ 1,400    ❤️ HP: 90    💥 Damage: 9   ⏱ Interval: 1.0 s    │
│ 🚀 Speed: 95 px/s   ⏳ Lifespan: 28 s   🎯 Loiters & auto-engages     │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ DAMAGES: Pirate troops • Bazooka troops • Pirate drones (dogfight) │
│ ❌ CANNOT HIT: Missiles • Factories • Fort                            │
├──────────────────────────────────────────────────────────────────────┤
│ 🎯 COUNTERED BY: Pirate drones • Bazooka troops                       │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Fast-response anti-ground — covers ground the troops miss│
│ 💡 TIP: Strong vs ground but pricey per DPS; mix with commandos       │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🔧 <b>Field Engineer</b> &nbsp; <code>UNLOCK: Campaign 2</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🔧  FIELD ENGINEER                        UNLOCK: Campaign 2        │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Cost: ◈ 800      ❤️ HP: 50     🔧 Repair: 6 HP/s                  │
│ 🚀 Speed: 42 px/s   ⏳ Lifespan: 35 s   🎯 Repairs nearest gem mine   │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ FIXES: Damaged gem mines (restores gem income)                     │
│ ❌ CANNOT: Fight — unarmed, must be escorted                          │
├──────────────────────────────────────────────────────────────────────┤
│ 🎯 COUNTERED BY: Pirate troops • Pirate drones • Bazookas             │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Keeping gem income alive after a ground raid             │
│ 💡 TIP: Only deploy once you own gem mines; screen him with commandos │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🕵️ <b>Spy Infiltration</b> &nbsp; <code>UNLOCK: Campaign 2</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🕵️  SPY INFILTRATION                     UNLOCK: Campaign 2        │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Cost: ◈ 3,000    ❤️ HP: 60    🚀 Speed: 48 px/s  ⏳ Lifespan: 40 s │
│ 🎯 Walks into the pirate fort → triggers ONE random outcome           │
├──────────────────────────────────────────────────────────────────────┤
│ 🎲 OUTCOMES (BALANCED — positive expected value):                     │
│    ✅ 60% SUCCESS  — damages fort (10% C2 · 25% C3 · 100% C4+)        │
│    ⚪ 25% NOTHING  — detected & extracted, no effect                  │
│    ❌ 15% DETECTED — spy eliminated, no fort effect                   │
├──────────────────────────────────────────────────────────────────────┤
│ 🎯 COUNTERED BY: Pirate security (the 25% + 15% failure chance)       │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: High-risk fort damage — great at Campaign 4+ (100%)      │
│ 💡 TIP: Screen the spy with commandos so it reaches the fort alive    │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🐆 <b>Leopard 2A6 Tank</b> &nbsp; <code>UNLOCK: Campaign 5</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🐆  LEOPARD 2A6                           UNLOCK: Campaign 5        │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Cost: ◈ 4,000    ❤️ HP: 250    💥 Damage: 4   ⏱ Interval: 2.5 s  │
│ 🚀 Speed: 18 px/s   ⏳ Lifespan: 60 s   🛡️ Heavy armor, low DPS      │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ DAMAGES: Pirate troops • Bazooka troops • Factories • Fort         │
│ ❌ CANNOT HIT: Missiles • Aircraft                                    │
├──────────────────────────────────────────────────────────────────────┤
│ 🎯 COUNTERED BY: Bazooka troops (anti-tank) • Brutes • Pirate drones  │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: A slow armored wall that soaks fire for your squishies   │
│ 💡 TIP: Screen with commandos; bazookas are its hard counter          │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🇺🇸 <b>M1A2 Abrams Tank</b> &nbsp; <code>UNLOCK: Campaign 8</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🇺🇸  M1A2 ABRAMS                          UNLOCK: Campaign 8        │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Cost: ◈ 6,000    ❤️ HP: 350    💥 Damage: 5   ⏱ Interval: 2.2 s  │
│ 🚀 Speed: 16 px/s   ⏳ Lifespan: 70 s   🛡️ Tougher, hits harder      │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ DAMAGES: Pirate troops • Bazooka troops • Factories • Fort         │
│ ❌ CANNOT HIT: Missiles • Aircraft                                    │
├──────────────────────────────────────────────────────────────────────┤
│ 🎯 COUNTERED BY: Bazooka troops (anti-tank) • Brutes • Pirate drones  │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: Mid-late armored anchor with more HP & DPS than Leopard  │
│ 💡 TIP: Still slow — pair with hunter drones for air cover            │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🇮🇱 <b>Merkava Mk.4 Tank</b> &nbsp; <code>UNLOCK: Campaign 12</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🇮🇱  MERKAVA MK.4                         UNLOCK: Campaign 12       │
├──────────────────────────────────────────────────────────────────────┤
│ 💰 Cost: ◈ 8,000    ❤️ HP: 450    💥 Damage: 6   ⏱ Interval: 2.0 s  │
│ 🚀 Speed: 14 px/s   ⏳ Lifespan: 80 s   🛡️ Elite armor, best DPS     │
├──────────────────────────────────────────────────────────────────────┤
│ ✅ DAMAGES: Pirate troops • Bazooka troops • Factories • Fort         │
│ ❌ CANNOT HIT: Missiles • Aircraft                                    │
├──────────────────────────────────────────────────────────────────────┤
│ 🎯 COUNTERED BY: Bazooka troops (anti-tank) • Brutes • Pirate drones  │
├──────────────────────────────────────────────────────────────────────┤
│ 💡 BEST FOR: The ultimate ground anchor — max HP, max damage, max life│
│ 💡 TIP: Slowest of the three; build the rest of your line around it   │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

---

## 🏴‍☠️ Enemy Compendium — Visual Reference Cards

<details>
<summary>🚀 <b>Pirate Missiles</b> — 3 Variants</summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│  PIRATE MISSILES — launched from the fort's active guns              │
├──────────────────────────────────────────────────────────────────────┤
│  Variant    Symbol   HP Mult   Speed    Impact Dmg   Reward          │
│  ─────────────────────────────────────────────────────────────────── │
│  Standard   🚀       1.0×     100%     7 + wave×.48  20 + wave×4     │
│  Armoured   🛡️🚀     1.8×     94%      10 + wave×.48  +20 bonus      │
│  Heavy      💣🚀     3.0×     82%      15 + wave×.48  +42 bonus      │
├──────────────────────────────────────────────────────────────────────┤
│  ✅ COUNTERED BY: All launcher tiers (air-to-air)                     │
│  ❌ IMMUNE TO: Ground troops • Tanks • Commandos (cannot reach air)   │
├──────────────────────────────────────────────────────────────────────┤
│  💡 TIP: Heavy missiles (×3 HP) demand Tier V+ or massed fire         │
│  💡 NOTE: ~58% target your factories; the rest hit random ground     │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>👟 <b>Pirate Ground Troops</b> — 3 Variants</summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│  PIRATE GROUND TROOPS — pour from the fort (Campaign 3+)             │
├──────────────────────────────────────────────────────────────────────┤
│  Variant   Symbol   HP     Speed   Damage   Behavior                 │
│  ─────────────────────────────────────────────────────────────────── │
│  Grunt     👟       1.0×   1.0×    1.0×     Standard march           │
│  Rusher    🏃       0.7×   1.5×    0.6×     Fast, fragile            │
│  Brute     💪       1.9×   0.7×    1.7×     Tanky, slow, high damage │
├──────────────────────────────────────────────────────────────────────┤
│  ✅ COUNTERED BY: Commandos • Hunter drones • Strike drones • Tanks   │
│  ❌ IMMUNE TO: Launchers • Aircraft (air units can't hit ground)      │
├──────────────────────────────────────────────────────────────────────┤
│  🎯 TARGETS (priority): Gem fields › Commandos › Engineers › Factories│
│                         › Launchers › Village (fallback)              │
│  💡 TIP: If a trooper reaches the village it costs 6% integrity       │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🎯 <b>Bazooka Troops</b> &nbsp; <code>UNLOCK: Campaign 5</code></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│ 🎯  BAZOOKA TROOPS                        UNLOCK: Campaign 5        │
├──────────────────────────────────────────────────────────────────────┤
│  ❤️ HP: 35 base   💥 Damage: 12 (high vs tanks)   ⏱ Interval: 1.8 s │
│  🚀 Speed: 65 px/s   ⏳ Lifespan: 30 s   🎯 Homing anti-tank rockets  │
├──────────────────────────────────────────────────────────────────────┤
│  ✅ TARGETS: Player tanks (priority) • Commandos • Engineers          │
│  ❌ IMMUNE TO: Nothing special — kill with any ground unit            │
├──────────────────────────────────────────────────────────────────────┤
│  🎯 COUNTERED BY: Commandos • Hunter drones • Strike drones           │
├──────────────────────────────────────────────────────────────────────┤
│  💡 TIP: They spawn by campaign, NOT gated on your tanks — screen     │
│     your armor with commandos or lose tanks fast                      │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>✈️ <b>Pirate Fighters & Attack Drones</b></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│  PIRATE AIR UNITS                                                    │
├──────────────────────────────────────────────────────────────────────┤
│  ✈️  ENEMY FIGHTERS                                                  │
│     • Fire rockets at your jets and industry                         │
│     • ✅ Countered by: Your fighters • High-tier launchers            │
│     • 💡 Keep air superiority or they shred your economy             │
├──────────────────────────────────────────────────────────────────────┤
│  🚁  PIRATE ATTACK DRONES   (Unlock: Campaign 2)                     │
│     ❤️ HP: 35   💥 Damage: 3.5   🚀 Speed: 65   ⏳ Life: 18 s         │
│     • Loiter & strafe commandos and factories                        │
│     • Spawn faster every wave & campaign                             │
│     • ✅ Countered by: Commandos • Hunter drones • Strike drones      │
│     • ❌ Cannot be hit by: Ground-only units' melee                  │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

<details>
<summary>🏰 <b>Pirate Fort</b> & 🏭 <b>Factory</b></summary>

```
┌──────────────────────────────────────────────────────────────────────┐
│  PIRATE STRUCTURES — the source of every raid                        │
├──────────────────────────────────────────────────────────────────────┤
│  🏰  PIRATE FORT                                                     │
│     • Spawns missiles, ground troops, and attack drones              │
│     • Repairs +10% between waves (up to 100%)                        │
│     • ✅ Damaged by: Aircraft • Support strikes • Spies • Ground units│
│     • 💀 DESTROY IT → all missile/drone/troop spawns stop            │
├──────────────────────────────────────────────────────────────────────┤
│  🏭  PIRATE FACTORY                                                  │
│     • Boosts missile launch rate (factory strength 22%–100%)         │
│     • Repairs +14% between waves                                     │
│     • ✅ Damaged by: Aircraft • Support • Ground troops              │
│     • 💡 Lower factory = slower pirate launches = breathing room     │
└──────────────────────────────────────────────────────────────────────┘
```

</details>

---

## 💰 Economy & Progression

### Economy
| Source | Rate |
|--------|------|
| Factory income | ◈ 40/min per factory (3 factories = 120/min max) |
| Gem mine income | ◈ 25/min per mine (up to 10 mines = 250/min max) |
| Wave completion bonus | ◈ 80 + wave × 20 |
| Missile intercept reward | ◈ 20 + wave × 4 (+ variant bonus) |
| Ground troop kill | ◈ 60 + wave × 6 (+ variant bonus) |
| Enemy fighter kill | ◈ 180 |
| Pirate drone kill | ◈ 140 |

### Campaign Progression
- **50 campaigns**, each with **3 waves** (150 waves total)
- Active pirate guns = min(50, campaign + campaign-wave - 1)
- Campaign pressure = 1 + min(0.42, (campaign-1) × 0.14)
- Each campaign victory awards a gem mine (max 10)
- Village heals +15%, factories heal +10% between campaigns
- **Gem mines** sit in the bottom grass strip — only ground troops & drones can reach them

### Difficulty Scaling
| Campaign | Active Guns | Wave 1 Missiles | Ground Troops | Pressure |
|----------|-------------|-----------------|---------------|----------|
| 1 | 1 | 2 | 0 | 1.00× |
| 5 | 5 | 10 | 0 | 1.56× |
| 10 | 10 | 20 | 8 | 1.42× |
| 25 | 25 | 50 | 23 | 1.42× |
| 50 | 50 | 90 (capped) | 28 (capped) | 1.42× |

---

## 🏆 Victory / Defeat Conditions

| Condition | Result |
|-----------|--------|
| Village integrity reaches 0% | **DEFEAT** — the village has fallen |
| Popularity below 50% at Campaign 25 | **ELECTION LOSS** — voted out, peace deal signed |
| 3 consecutive campaign timer failures | **DEFEAT** — frontier abandoned |
| Survive all 50 campaigns | **TOTAL VICTORY** — pirate threat permanently eliminated |

**Popularity** is recalculated each campaign from: village health, industry health, credits, kills, gem mines owned, and a penalty if the fort survived.

---

## 🛠️ Technical Details

- **Single HTML file** — everything (HTML, CSS, JavaScript, audio) in one file
- **No dependencies** — no frameworks, no libraries, no build tools
- **Procedural audio** — all sound effects generated via Web Audio API
- **Canvas rendering** — all visuals drawn on HTML5 Canvas (1280×720, 60 FPS)
- **Self-contained** — works offline, no internet required
- **File size:** ~275 KB

### Browser Compatibility
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Mobile Support
- Responsive layout adapts to phone screens
- Touch controls: tap to select, tap to deploy
- Audio requires first interaction (browser policy)

---

## 📁 Files in This Repository

| File | Description |
|------|-------------|
| `index.html` | **The game.** Open this to play. |
| `README.md` | This file. |

---

## 🚀 Uploading to GitHub Pages (so anyone can play in-browser)

GitHub Pages lets you host a website directly from your GitHub repository for free.

### Step 1: Create a GitHub Repository
1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click the **"+"** icon in the top-right → **"New repository"**
3. Name it `skyguard` (or whatever you like)
4. Set it to **Public**
5. Check **"Add a README file"**
6. Click **"Create repository"**

### Step 2: Upload the Game File
1. In your new repository, click **"Add file"** → **"Upload files"**
2. **Rename the game file to `index.html`** before (or during) upload — this gives you a clean URL
3. Also upload this `README.md` (or replace the auto-generated one)
4. Write a commit message like "Add game and README"
5. Click **"Commit changes"**

### Step 3: Enable GitHub Pages
1. In your repository, go to **Settings** (top tab)
2. In the left sidebar, click **"Pages"**
3. Under **"Build and deployment"**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)` / **Save**
4. Wait 1-2 minutes for the green bar: "Your site is live at..."

### Step 4: Share the Link
Your game will be live at:
```
https://YOUR_USERNAME.github.io/skyguard/
```

> 💡 **Why `index.html`?** Renaming the file to `index.html` gives you a clean root URL with no `%20` or special-character encoding. If you keep the original long filename, the URL would include encoded spaces and dashes.

### Step 5 (Optional): Custom Domain
If you own a domain, you can configure it under Settings → Pages → Custom domain.

---

## 🔄 Changelog

### Version 2.0 (BALANCED) — Current
- ✅ Campaign clock (90s timer, prevents turtling)
- ✅ Economy rebalanced (factory 60→40/min, gem 40→25/min, wave bonus reduced)
- ✅ Spy fixed (60% success / 25% nothing / 15% detected — no more betrayal)
- ✅ Missile HP curve smoothed (0.20→0.12 per wave, multipliers reduced)
- ✅ Launcher damage scales with campaign (+6% per campaign)
- ✅ Aircraft require 3+ launchers before purchase
- ✅ Bazooka troops spawn by campaign (not gated on player tanks)
- ✅ High-tier launcher costs reduced (Patriot 1400→1100, S-400 2200→1600, THAAD 3200→2200, S-500 4400→3000)
- ✅ Enhanced audio: master volume + compressor + throttling + 17 new sound effects
- ✅ Voice-like deployment calls ("YES SIR!", "SAVE OUR LAND", "FIRE!", "Rolling out", "Cleared hot", "On it!")
- ✅ Epic victory sequence at campaign 50

### Version 1.0 (Original)
- Initial release with 7 launcher tiers, 3 aircraft, 4 support units, ground invasion system, 50 campaigns

---

## 📜 License

This game is free to play, modify, and share. Have fun!

---

## 🙏 Credits

**SKYGUARD — Defend the Village**
Designed and balanced using evidence-based simulation testing (1,900+ Monte Carlo runs across 7 strategy bots).

> *"The frontier stands. The village endures. The pirates are no more."*

---

### Ready to play?

👉 **[Download the game](./index.html)** and open it in your browser!

Or if it's already on GitHub Pages, just visit your live link and start defending! 🛡️

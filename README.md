# Ember Depths

A 2D side-scrolling roguelike dungeon crawler built as a single HTML file — no install required.

**[Play in browser](https://parrotpeep.github.io/DUNGEON-2D/)** · Open `index.html` locally to play offline.

---

## Gameplay

Fight through a 7-room dungeon filled with fire-themed enemies, grab loot from treasure chests and shrines, and take down **The Molten King** at the end. Survive long enough to earn coins and unlock the ultimate weapon.

- **Movement** — A / D or Arrow Keys to move, W / Up to jump
- **Attack** — J or Left Click (aim with the mouse)
- **Dodge** — Spacebar (costs stamina, grants brief invincibility)
- **Interact** — E (chests, shrines, secret rooms)
- **Block** — Hold Down (Shield weapon only)

---

## Weapons

10 weapon types with 5 rarity tiers (Common → Rare → Epic → Legendary → Boss):

| Weapon | Damage | Style |
|---|---|---|
| Sword | 18 | Melee |
| Twin Dagger | 14 | Melee (fast) |
| Spear | 23 | Melee (long range) |
| Axe | 27 | Melee |
| War Hammer | 34 | Melee + shockwave |
| Battle Shield | 22 | Melee + block |
| Bow | 9 | Ranged |
| Staff | 11 | Ranged (magic) |
| Frost Wand | 10 | Ranged (magic) |
| Crossbow | 13 | Ranged (very fast) |
| **Molten Greatblade** | **40** | **Boss weapon (100 coins)** |

Higher rarity multiplies your weapon's power up to **2.4x**.

---

## Enemies

| Enemy | HP | Notes |
|---|---|---|
| Fire Imp | 24 | Ranged attacker |
| Lava Slime | 42 | Splits into 2 on death |
| Flame Knight | 56 | Blocks from the front |
| Magma Bat | 20 | Fast flying ranged |
| Exploder | 20 | Explodes on death |
| Inferno Brute | 150 | Elite with shockwave slams |
| **The Molten King** | **360** | **3-phase boss** |

---

## Room Types

Each run is 7 rooms — the type of rooms 2–6 is randomized:

- **Combat** — wave of enemies
- **Hazard** — lava floors + vents, enemies
- **Treasure** — chest with supplies (hold Down + E for a harder chest and rare loot)
- **Mystery Shrine** — heal, power-up, or gamble
- **Elite** — single Inferno Brute
- **Boss** — The Molten King (final room)

---

## The Molten King

Three-phase fight that gets more aggressive as his health drops:

- **Phase 1** (100–50% HP) — Crown Volley, Lava Pillars, Shockwave
- **Phase 2** (50–20% HP) — Adds Charging Dash, summons minions
- **Phase 3** (under 20% HP) — Full burn mode, all attacks active

Beating him awards a permanent weapon and **Lava Boss Coins**.

---

## Progression

- **Coins** — Easy: 1 · Medium: 3 · Hard: 5 per clear
- Coins persist between runs and carry over on death
- Spend **100 coins** to unlock the **Molten Greatblade**
- Harder difficulty = better loot odds on boss drop

---

## Difficulty

| Difficulty | Damage Taken | Coins | Loot |
|---|---|---|---|
| Easy | 45% | 1 | Mostly Common/Rare |
| Medium | 70% | 3 | Balanced |
| Hard | 95% | 5 | Epic/Legendary often |

---

## Secret

There's a hidden Staff Room. Try the number pad.

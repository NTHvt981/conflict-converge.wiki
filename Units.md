# Units

Both sides are mirrored: identical units, identical costs, identical rules. Every number below
is a base value — nothing scales with veteran status or upgrades.

Bootcamp trains the infantry rows, Workshop trains the vehicle rows. Build time is
`2 + cost in iron / 50` seconds, which is why the expensive units take longer.

## Infantry

| Unit | Cost (I/O) | Build | HP | Armor | Damage | Power | Range | Cooldown | Speed | Sight |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rifle Infantry | 25 / 0 | 2.5s | 100 | Rubber | Kinetic | 10 | 128 | 1.0s | 64 | 320 |
| Anti-Armor | 30 / 5 | 2.6s | 90 | Rubber | Explosive | 25 | 128 | 1.5s | 64 | 320 |
| Engineer | 40 / 0 | 2.8s | 60 | Rubber | — | 0 | 64 | 1.0s | 64 | 256 |
| Medic | 30 / 0 | 2.6s | 60 | Rubber | — | 0 | — | 1.0s | 64 | 256 |

## Vehicles

| Unit | Cost (I/O) | Build | HP | Armor | Damage | Power | Range | Cooldown | Speed | Sight |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IFV | 80 / 20 | 3.6s | 200 | Steel | Kinetic | 15 | 192 | 0.8s | 128 | 384 |
| Artillery | 120 / 40 | 4.4s | 150 | Steel | Explosive | 40 | 384 | 3.0s | 48 | 320 |
| Light Tank | 150 / 50 | 5.0s | 300 | Steel | Kinetic | 20 | 192 | 1.2s | 96 | 320 |
| Heavy Tank | 250 / 100 | 7.0s | 500 | Composite | Explosive | 35 | 224 | 1.8s | 64 | 320 |

Ranges are in world units against a 64-unit tile, so an Artillery (384) covers six tiles and
outranges every other unit by 160.

## Roles

| Unit | Role |
| --- | --- |
| Rifle Infantry | Cheap line holder and scout. Enough sight to watch a flank. |
| Anti-Armor | Tank hunter: the best damage per iron against Steel armor. Rifle Infantry is the cheaper anti-infantry pick. |
| Engineer | Harvests by standing on a node, repairs vehicles and buildings, never fights. |
| Medic | Heals infantry only, never fights, never repairs buildings. |
| IFV | Fast skirmisher and the best scout: fastest unit with the widest sight. |
| Artillery | Siege. Fires past every other unit's range and can shell into fog with no penalty. |
| Light Tank | Main battle tank. The default answer to almost everything. |
| Heavy Tank | Breakthrough. Highest HP and damage, resistant to explosive hits, slow to reach the fight. |

**Engineers** harvest about 10 iron/s or 8 oil/s while standing on a node, and repair at
15 HP/s within 128 range. Repairing costs nothing but time. Their auto-repair toggle keeps them
busy on nearby damaged vehicles and buildings without orders.

**Medics** heal infantry-class units (Rifle, Anti-Armor, Engineer, Medic) at 15 HP/s within
128 range. They cannot heal vehicles or repair buildings — that is the Engineer's job.

## Armor and damage

Every attack has a damage type; every unit has an armor type. Damage dealt is attack power
times the multiplier below. Armor is a category, not a number — there is no armor value to
subtract, so a Rifle's 10 kinetic becomes 7.5 against Rubber and 5 against Composite.

| Attacker \ Defender | Steel | Rubber | Composite |
| --- | --- | --- | --- |
| Kinetic | 1.00 | 0.75 | 0.50 |
| Explosive | 1.25 | 1.00 | 0.75 |

| Armor | Units | Takes extra from | Takes less from |
| --- | --- | --- | --- |
| Rubber | All infantry | — | Kinetic (0.75) |
| Steel | IFV, Artillery, Light Tank | Explosive (1.25) | — |
| Composite | Heavy Tank | — | Explosive (0.75), Kinetic (0.50) |

So Anti-Armor (25 explosive) hits a Light Tank for 31.25 and a Heavy Tank for 18.75, while a
Light Tank (20 kinetic) hits a Heavy Tank for only 10.

## Time to kill

Duel, no maneuvering, both units in range from the start:

| Matchup | Shots | Time |
| --- | --- | --- |
| Rifle vs Rifle | 14 | ~14s |
| Light Tank vs Rifle | 7 | ~8s |
| Anti-Armor vs Light Tank | 10 | ~14s |
| Anti-Armor vs Heavy Tank | 27 | ~40s |
| Light Tank vs Light Tank | 15 | ~18s |
| Heavy Tank vs Heavy Tank | 20 | ~35s |
| Artillery vs Light Tank | 6 | ~18s |

Duels are long, so numbers and focus fire decide fights more than raw stats. Two Anti-Armor
kill a Heavy Tank in half the time, and eight of them cost about the same as the tank.

## Buildings

| Building | Cost (I/O) | HP | Footprint | Build time | Purpose |
| --- | --- | --- | --- | --- | --- |
| Base | 350 / 100 | 400 | 2x2 | 3s | +2 iron/s and +1 oil/s while operational |
| Depot | 150 / 0 | 200 | 1x1 | 2s | +1000 storage cap; drop-off for AI harvest loops |
| Bootcamp | 200 / 0 | 350 | 2x2 | 4s | Trains infantry |
| Workshop | 300 / 0 | 500 | 3x3 | 5s | Trains vehicles |

Buildings are placed, then construct themselves behind a progress bar. A site earns nothing,
trains nothing, and cannot be repaired until it finishes.

## Economy

| Source | Rate |
| --- | --- |
| Base (each, operational) | 2 iron/s + 1 oil/s |
| Engineer on an iron node | 10 iron/s |
| Engineer on an oil node | 8 oil/s |
| Starting stockpile | 1000 iron, 500 oil |
| Storage cap | 500 base, +1000 per Depot |

Base income stops at the storage cap; harvesting does not. Because you start with 1000 iron
against a 500 cap, the opening base trickle only resumes once you spend below 500 — a Depot is
worth building early if you want that passive income at all. Nodes run dry and refill after a
delay, so a fixed Engineer eventually needs a new node.

## Counters at a glance

- **Numbers beat stats.** One-on-one a Light Tank kills an Anti-Armor in about 7s, but five
  Anti-Armor cost the same as one Light Tank and delete it in two volleys. Grouping is the
  whole skill of the infantry game.
- **Mass infantry beats unsupported tanks.** Anti-Armor trades up against Steel, and Rifle
  Infantry is cheap enough to surround and absorb shots.
- **Artillery beats static positions and clumped infantry**, and loses to anything fast that
  closes the 384 range gap. It also fires into fog with no penalty, so it can shell a base it
  cannot see.
- **Heavy Tanks win head to head but cost 1.7x a Light Tank** and arrive slower; Anti-Armor in
  depth is the cheaper answer.
- **Medics keep infantry fights alive**; they do nothing for vehicles, and nothing for
  buildings. Engineers cover the other half.
- The damage matrix has only kinetic and explosive in play — there is no air layer and no
  energy damage in this demo.

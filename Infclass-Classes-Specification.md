This page contains the classes specification. It is different from a help page but can be used to get some extra information.

## Table of Content
- [Humans](#Humans)
  - [Mercenary](#Mercenary)
  - [Medic](#Medic)
  - [Hero](#Hero)
  - [Engineer](#engineer)
  - [Electrician](#electrician)
  - [Soldier](#soldier)
  - [Ninja](#ninja)
  - [Sniper](#sniper)
  - [Scientist](#scientist)
  - [Biologist](#biologist)
  - [Looper](#looper)
- [Zombies](#Zombies)
  - [Smoker](#smoker)
  - [Boomer](#boomer)
  - [Hunter](#hunter)
  - [Bat](#bat)
  - [Ghost](#ghost)
  - [Spider](#spider)
  - [Ghoul](#ghoul)
  - [Slug](#slug)
  - [Voodoo](#voodoo)
  - [Witch](#witch)
  - [Undead](#undead)

# Humans
### Mercenary
### Medic
### Hero

- Infected damage replaced with non-infected damage of [12 points](https://github.com/infclass/teeworlds-infclassR/blob/1a16492ac5bc5ad04fce44962d199b62c79c0838/src/game/server/infclass/classes/humans/human.cpp#L475-L480).

### Engineer

### Soldier
- A soldier places three bombs at time (each 'fire' triggers one bomb)
- One bomb creates three explosions which damage depends on the charges and distance; a character can be hit from the three explosions and get up to `6 + 6*6 + 6*12 = 114` points of damage.
- The bomb explosion shape depends on the soldier position!

### Ninja
- Ninja gains 4 HP when killing the target ([source](https://github.com/InfectionDust/teeworlds-infclassR/blob/5b0efd9ddb0a576366dcfc47d271249822ba1c7a/src/game/server/gamemodes/mod.cpp#L933))

### Sniper
- Base laser damage: random(10, 13)
- Locked position laser damage: 30

### Scientist
- After [15 kills](https://github.com/InfectionDust/teeworlds-infclassR/blob/a0b530e700a0e61969fbdcef6b72102c2eb1e5b7/src/engine/shared/config_variables.h#L153) a scientist [gets](https://github.com/InfectionDust/teeworlds-infclassR/blob/a0b530e700a0e61969fbdcef6b72102c2eb1e5b7/src/engine/shared/config_variables.h#L154) a white hole ([source](https://github.com/InfectionDust/teeworlds-infclassR/blob/a0b530e700a0e61969fbdcef6b72102c2eb1e5b7/src/game/server/entities/character.cpp#L1471))
- Mine damage depends on the time and distance and vary in range from `5` to `20`)
- The teleport range limit is `500` ([source](https://github.com/infclass/teeworlds-infclassR/blob/1a16492ac5bc5ad04fce44962d199b62c79c0838/src/game/server/infclass/classes/humans/human.cpp#L2032))

### Biologist
- The mine makes 'laser explosion' which emits 15 lasers with `10` damage, so the total max damage is `150`.

### Looper

# Zombies
### Smoker
### Boomer

Explosion

|Parameter|Value|
|--|--|
|Damage|14|
|Force|52|
|Inner radius|60|
|Outer radius|80.5|

### Hunter
### Bat
### Ghost
### Spider
### Ghoul
### Slug
### Voodoo
### Witch
### Undead

# Proposed classes

### Electrician

#### Hammer
Hammer creates a High Voltage Box. Using hammer with an active High Voltage Box makes a Discharge.

#### Gun
Gun is the default gun.

#### Shotgun
Shotgun is replaced with a chaining laser.

The laser base damage is `inf_chaining_laser_base_damage = 5`. After hitting the main target, the laser bounces up to `inf_chaining_laser_bounce_max_distance = 320` units from the center of the target to another nearest target that was not hit by this laser shot. The damage reduced by 1 with each target hit (thus the max number of hit targets equals to the base damage).

The laser deals twice more damage to electrically shocked targets.

The laser deals the damage to all targets immediately in one game tick.

Weapon parameters:
- Fire delay: `500` ms
- Ammo regeneration interval: `7000` ms
- Max ammo: `10`

#### Laser Rifle
The laser is a linking laser. It doesn't deal any damage. Instead it creates a link between the hit infected and the box. The max distance between the laser target and the box is the max link length `inf_voltage_box_range = 800` adjusted by a threshold value `16`. In other words, the default effective distance is `800-16=784`. The threshold is needed to avoid instant damage on linking.

Hitting an infected that's out of box's range makes no effects.

There are information messages:
1. The laser is selected without an active High Voltage Box
2. The laser hit a target out of the box range

Weapon parameters:
- Fire delay: `250` ms (the same as Looper laser)
- Ammo regeneration interval: `6000` ms
- Max ammo: `10`

#### High Voltage Box

The High Voltage Box is a non-automatic trap for infected. A newly placed Box has `inf_voltage_box_charges = 2` charges. A charged Box is always linked against the owner and may be linked against some infected using the linking laser.

A Box discharge can be triggered in a different ways:

1. The Owner can use Hammer to manually trigger a *Normal* discharge of the Box.
2. A linked character (infected) can be killed or died on its own, triggering a *Free* discharge of the linked Box.
3. A linked character (infected or the Owner) can be positioned out of the Box range (`inf_voltage_box_range = 800`). Linked infected characters causing a *Normal* discharge but the Owner triggers a *Final* discharge.

The discharge types are different only in terms of the taken charges:

- *Normal* discharge takes one charge,
- *Free* discharge does not take any charge,
- and the *Final* discharge removes all charges.

The Box `base_damage = 10` and its own `inner_radius = 2 * 32`. In a case of the discharge, the Box deals `base_damage * links_number` damage to all infected in the `inner_radius`.
The discharge always triggers an electric explosion effect with the same radius (`2` tiles) at the Box position to visualize the inner damage radius.

In the same case of the discharge, the box also deals `base_damage * crossed_links` damage to each enemy outside of the `inner_radius`. The `crossed_links` number is specific for every target. The target considered as crossing a link if it is closer than `link_width = 16` from the link.
Each hit out of the `inner_radius` triggers a small electric explosion visual effect.

All hit targets also become "electrically shocked" for `1` second.
The "shock" effect does the same as freeze (stun) but it needs to be a separate effect to keep the freeze as is (and continue to properly calculate the freezer (e.g. Ninja) rewards).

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

## Humans
### Mercenary
### Medic
### Hero
### Engineer
### Electrician

#### Hammer
Hammer creates a High Voltage Box. Using hammer with an active High Voltage Box makes a Discharge.

#### Gun
Gun is the default gun.

#### Shotgun
Shotgun is replaced with a chaining laser.

The laser base damage is `inf_chaining_laser_base_damage = 5`. After hitting the main target, the laser bounces up to `inf_chaining_laser_bounce_max_distance = 320` units from the center of the target to another nearest target. The damage reduced by 1 with each target hit (thus the max number of hit targets equals to the base damage).

The laser deals twice more damage to electrically shocked targets.

#### Laser rifle
The laser is a linking laser. It doesn't deal any damage. Instead it creates a link between the hit infected and the box. The max distance between the laser target and the box is the max link length `inf_voltage_box_link_length = 640` adjusted by a threshold value `16`. In other words, the default effective distance is `640-16=624`.
Hitting an infected that's out of box's range makes no effect.

There are information messages:
1. The laser is selected without an active High Voltage Box
2. The laser hit a target out of the box range

#### High Voltage Box

### Soldier

### Ninja
- Ninja gains 4 HP when killing the target ([source](https://github.com/InfectionDust/teeworlds-infclassR/blob/5b0efd9ddb0a576366dcfc47d271249822ba1c7a/src/game/server/gamemodes/mod.cpp#L933))

### Sniper
- Base laser damage: random(10, 13)
- Locked position laser damage: 30

### Scientist
- After [6 kills](https://github.com/InfectionDust/teeworlds-infclassR/blob/a0b530e700a0e61969fbdcef6b72102c2eb1e5b7/src/engine/shared/config_variables.h#L153) a scientist get [a chance](https://github.com/InfectionDust/teeworlds-infclassR/blob/a0b530e700a0e61969fbdcef6b72102c2eb1e5b7/src/engine/shared/config_variables.h#L154) to create a white hole ([source](https://github.com/InfectionDust/teeworlds-infclassR/blob/a0b530e700a0e61969fbdcef6b72102c2eb1e5b7/src/game/server/entities/character.cpp#L1471))

### Biologist
### Looper

## Zombies
### Smoker
### Boomer
### Hunter
### Bat
### Ghost
### Spider
### Ghoul
### Slug
### Voodoo
### Witch
### Undead

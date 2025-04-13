# Differences to the normal gameplay

## General
- Infection damage is disabled. The infected can not turn a human into infected (only kill)
- Infection zone deals `3` damage per `0.25` sec (instead of instant infection/kill)
- 'Call witch' feature is disabled
- The infected can not heal each other with hammers
- The Taxi feature is disabled
- In the end of each round the survived players receive 10/8/6/4/2/2 overall HP (depending on the difficulty)

## Classes

> [!IMPORTANT]
> [Soldier](https://github.com/infclass/teeworlds-infclassR/wiki/Infclass-Classes-Specification#soldier) class is disabled because Soldier places 3 bombs with 114 damage per bomb, which is a no-go.
>
> Engineer class is disabled because 'instantly killing everyone' laser wall is also a no-go.
>
> The remaining 8 classes provides the wanted diversity and there is no plan to add new human classes to survival rounds/games.

Players can take up to 3 class-specific upgrades. See the list of upgrades [here](https://github.com/infclass/teeworlds-infclassR/wiki/Class-upgrades).

### Mercenary
- Mercenary receives 1 laser ammo per kill (in normal mod the reward is 3 laser ammo per kill)

### Medic
- <s>Shotgun force reduced from 10 to 6</s> (the change applied to the normal game as well, so this is not survival specific anymore)
- <s>Laser replaced with Tranquilizer rifle which puts infected to sleep for up to 4.0 seconds.</s> (the change applied to the normal game)
- Tranquilizer shot doze changed from 4.0 to 7.5 for survival games. The effect duration depends on the target max HP, and the limit is 1125 HP with duration 1.0 sec.

### Ninja
- Ninja receives 1 HP per kill with Katana
- Ninja targets disabled
- Katana damage is set to 10 (the normal damage is `9`; damage 10 corresponds to one 'Sword strength' reward received)

### Hero
- Hero flag cooldown is changed to 30 seconds (regardless of the players number)

### Scientist
- The WhiteHole is always enabled (regardless of the players number)
- The WhiteHole lifespan is reduced to 15 seconds (and to 12 seconds in *hardmode*)

### Looper
- The laser MaxAmmo reduced from 20 to 15

## Hardmode
There is a hardmode which is enabled for level10 and will be optionally enabled in survival games (those with custom maps and many waves).
In hardmode:
- White Hole lifespan is 12 seconds
- Bots hook delay reduced by 0.5 sec (to about 0.5 sec in total)
- Boomers explosion spreads slime
- Humans objects are kept in game after the human died (so the objects still benefit the team)
- Humans are not revived and can't join the game between rounds
- <s>Revived infected (bots-medics) are kept between rounds</s> (the revival laser is now replaced with tranquilizer rifle)

# Planned changes
- [ ] All hero flags should be spawned at once (probably we'd have to thin them out). Flag should disappear for a long while (5 minutes) on taken.

Probably we'd need to limit the Hero benefit from the "free" flags or maybe the hero won't be able to take flags which won't benefit the team. Maybe we'd better to share the flags and their effect among all heroes, and give +5 hp +5 armor to all heroes on hero flag taken.

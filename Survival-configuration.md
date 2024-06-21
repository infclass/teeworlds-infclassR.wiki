## Survival configuration

### Config variables

| Variable | Description | Default |
| -------- | ----------- | ------- |
|`inf_bot_lives`|Defines the default bot lives for kill-based survival rounds|`0`|
|`inf_survival_infected_spawning_delay`|Defines the default interval between death and new spawn for the infected|`7`|

### Commands

- [`survival_conf`](#survival_conf)
- [`survival_clear_conf`](#survival_clear_conf)
- [`survival_add_wave`](#survival_add_wave)
- [`survival_conf_wave`](#survival_conf_wave)

### survival_conf

Syntax: `survival_conf s[option] ?i[value]`

Options:
- `max-players`. `0` for unlimited.
- `hardmode`. `0` means OFF, `1` means `ON`. See [Survival-mod#hardmode](https://github.com/infclass/teeworlds-infclassR/wiki/Survival-mod#hardmode).

Examples:
- `survival_conf max-players 8`
- `survival_conf hardmode 1`

The command prints the current option value if a new value is not given.

Example:
```
rcon> survival_conf max-players
server: survival_conf 'max-players' value is 4
```

### survival_clear_conf

Syntax: `survival_clear_conf` (no arguments).

Resets the current survival configuration

### survival_add_wave

Syntax: `survival_add_wave i[wave] ?s[name]`.

Adds a new wave under optional name [name]. Use an incremental natural number for the [wave].

Example: `survival_add_wave 1 "The First Wave"`

### survival_conf_wave

Syntax: `survival_conf_wave i[wave] s[action] s[class] ?s[spawn=<>s] ?s[lives=<>] ?s[hp=<>] ?s[respawn=<>s] ?s[drop_level=<>] ?s[tweaks=<>]`.

Configures wave [wave]. The only action available for now is `add`.

Arguments:
- `[class]` (mandatory). Valid values:
  - `random`
  - `smoker`
  - `boomer`
  - `hunter`
  - `bat`
  - `ghost`
  - `spider`
  - `ghoul`
  - `slug`
  - `voodoo`
  - `witch`
  - `undead`
  - `tank`
  - `spitter`
- `[spawn=<>s]` (optional). Valid values:
  - `asap`
  - any integer in range from 1 to 999 with suffix `s`
- `[lives=<>]` (optional). Valid values:
  - any integer in range from 1 to 999
- `[hp=<>]` (optional). Valid values:
  - any integer in range from 1 to 9999
- `[respawn=<>s]` rate (optional). Valid values:
  - positive floating point number in range from 1 to 100 with suffix `s`

  If the argument is not given then the default rate `inf_survival_infected_spawning_delay` will be used instead.

  Example: `respawn=2.5s`
- `[drop_level=<>]` (optional). Makes the bot dropping an upgrade with level `drop_level` at max. Valid values:
  - integer in range from 1 to 99 (though only first three levels implemented at this moment)
  
  If the level is already taken by the player or there is an already spawned pickup for that player, then the new pickup won't appear.

- `[tweaks=<>]` (optional). Valid tweaks:
  - `no-hook`
  - `weak-hook`
  - `strong-hook` (use the full duration of hook)
  - `threat-aware` - enables detection of threats placed by humans
  - `can-flee` - makes the bot flee when a human comes closer than a certain distance (16 tiles for Spitter and 7 tiles for Witch)

  The tweaks should be comma-separated. If no `hook` tweak given, then the bot hooks "normally" (so there are four levels of hook enablement: disabled, weak (150% delay, 75% max duration), normal, and strong (75% delay, 100% duration).

  Examples:
  - `tweaks=weak-hook`
  - `tweaks=threat-aware,can-flee`

Examples:
- `survival_conf_wave 1 add bat spawn=30s lives=1 drop_level=1 hp=240 tweaks=weak-hook`
- `survival_conf_wave 3 add slug spawn=asap`
- `survival_conf_wave 3 add ghost spawn=20s lives=6 respawn=0.5s hp=2`
- `survival_conf_wave 5 add ghoul spawn=20s respawn=5s hp=60 lives=2 drop_level=2`

## Contribution

Git workflow:

- If you contributed before (have some commits in this repo) then just ask the access to the repository in the [discord channel](https://discord.gg/Sxk5ssv) or the in-game chat.
- Branch from `production` and push commits to your own branch (per-feature or a continual branch): `<username>/<branchname>`. E.g.: `kaffeine/rockets`, `kaffeine/jockey`, `kaffeine/staging`.

## Code organization

- Infclass specific parts should be in InfClass* classes. The goal here is to make it possible to later switch the base class (CPlayer, CCharacter, etc) classes to DDNet implementation.
- Classes outside of `game/server/infclass` should be kept closer to the vanilla and/or DDNet versions.
- Gameplay class specific stuff should be implemented in `game/server/infclass/classes/` or maybe in the InfC controller or entity, depending on the case.
- Probably `CInfClassHuman` and `CInfClassInfected` will have per gameplay-class subclasses, but at least for the tra1nsition period it is easier to use only those two big subclasses (until the stuff sorted out).

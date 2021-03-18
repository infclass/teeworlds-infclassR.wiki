## Contribution

Git workflow:

- If you contributed before (have some commits in this repo) then just ask the access to the repo at discord on in-game.
- Branch from `production` and push commits to your own branch (per-feature or a continual branch): `<username>/<branchname>`, `kaffeine/rockets`, `kaffeine/jockey`, `kaffeine/wip`.

## Code organization

- Infclass specific parts should be in InfClass* classes. The goal here is to make it possible to later switch the base class (CPlayer, CCharacter, etc) classes to DDNet implementation.
- Classes outside of `game/server/infclass` should be kept closer to the vanilla and/or DDNet versions.
- Gameplay class specific stuff should be implemented in `game/server/infclass/classes/` or maybe in the InfC controller or entity, depending on the case.
- `CInfClassHuman` and `CInfClassInfected` will have per gameplay-class subclasses, but for some transition period it is easier to use only those two big subclasses.

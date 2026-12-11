# Admin Commands

Administrative commands under `/nationadmin` allow server operators and staff to inspect, modify, or clean up nations without needing nation leadership permissions.

## Permission Requirements
* Requires operator (`OP`) permission level (`[e.g., permission level 3 or 4]`) or equivalent server permission node.

## Command Reference

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `/nationadmin [nationInfo]` | `[nation]` | `[Inspects raw nation data.]` |
| `/nationadmin [disband]` | `<nation>` | `[Force-disbands a nation and clears its member records.]` |
| `/nationadmin [setLeader/removeLeader]` | `<nation> <player>` | `[Forcibly adds or removes a leader of the given nation.]` |
| `/nationadmin [setMember/removemember]` | `<nation> <player>` | `[Adds or removes a player from a nation directly.]` |
| `/nationadmin [storageSave]` |  | `[Forcibly saves the JSON file that stores all the nation info.  ]` |
| `/nationadmin [crownTransfer]` | `<nation name> <player> | `[Moves the given nation's crown to the given player]` |

## Troubleshooting Admin Commands
* Ensure the world has finished loading (`ServerStartingEvent` / `ServerStartedEvent`) so `NationDataStorage` is initialized.
* When targeting offline players by name, the player must have logged onto the server previously so their profile/UUID is resolvable.
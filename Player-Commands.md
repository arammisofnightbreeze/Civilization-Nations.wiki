# Player Commands

Commands available to regular players and nation leaders. Replace `<angled>` parameters with your own values.

## Core Commands

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `/nation create` | `<name> <prefix> <p1> <p2> <p3> <p4>` | Founds a new nation with a name (max 32 chars), chat/display prefix (max 8 characters), and 4 other recognized players. |
| `/nation addMember` | `<player>` | `Example: Invites a recognized player to join your nation.` |
| `/nation removeMember` | `<player>` | `Example: Removes a recognized player from your nation if doing so would not bring you below the 5 member minimum.  <player> can be yourself to leave a nation.` |
| `/nation addLeader` | `<player>` | `Promotes a current member of your nation to Leader, which grants them crown functionality and access to more commands.` |
| `/nation removeLeader` | `<player>` | `Demotes a leader if doing so would not bring you below the 1 leader minimum.` |
| `/nation disband` |  | `Disbands your nation.  Must be a leader to do so.` |
| `/nation renameName` | <name> | `Changes your nation's name.` |
| `/nation renamePrefix` | <prefix> | `Changes your nation's prefix.` |
| `/nc` | `<message>` | `Private nation chat.`

## QOL Commands

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `/nation members` | `<nation>` | `Lists the members of your own nation if no argument is given, otherwise gives the member list of the given nation.`
| `/nation leaders` | `<nation>` | `Lists the leaders of your own nation if no argument is given, otherwise gives the leader list of the given nation.`
| `/transferCrown` | `<player>` | `As the crown cannot be stored or dropped, this is how you give it to other players.`
| `/claimCrown` | `<player>` | `If the crown is stored, you can use this to recieve it if you are listed as the recipient.  More in Items & Mechanics`

## Chunk Commands

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `/nation claim` |  | `Claims the chunk you are in for your nation.`
| `/nation unclaim` |  | `Unclaims the chunk you are in for your nation.`
| `/checkclaim` | `` | `Lists the nation(s) that have claimed the chunk you are in.` 

## Diplomacy & Warfare 

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `/nation ally` | `<nation>` | `Proposes an alliance with selected nation.` |
| `/nation acceptally` | `<nation> <true/false>` | `[Either accepts or declines the alliance request.` |
| `/nation unally ` | `<nation>` | `Ends your alliance with the selected nation.` |
| `/nation declareWar ` | `<nation>` | `Declares war on the selected nation` |
| `/nation surrender ` | `<nation>` | `Offers to surrender to the enemy nation.` |
| `/nation acceptSurrender ` | `<nation> <true/false>` | `Either accepts or declines the surrender.` |

## Common Error Messages
* **`You must give 4 other player names to found the nation!`** — One or more player arguments were blank.
* **`You cannot list yourself as one of the other 4 players!`** — The founder is automatically set as leader and cannot be listed in the 4 founding member slots.
* **`You cannot list duplicate players!`** — Two or more founding member slots resolved to the same player.
* **`<name> is not a recognized player!`** — The player name has never logged onto the server or does not match a valid profile.
* **`That nation name is too long, limit is 32 characters.`** — Shorten the nation name to 32 characters or fewer.
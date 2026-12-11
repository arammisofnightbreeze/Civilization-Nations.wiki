# Getting Started

This guide covers installing **Civilization: Nations** (`nationsmod`) and founding your first nation in-game.

## Requirements
* **Minecraft:** `1.21.x`
* **Mod Loader:** NeoForge (`21.1.268` or compatible `1.21.x` build)
* **Installation:** Required on both the **client** and the **server**

## Installing the Mod
1. Install NeoForge for Minecraft `1.21.x`.
2. Download the latest `nationsmod` `.jar` from CurseForge or GitHub Releases.
3. Place the `.jar` file into your `mods/` folder on both the server and every connecting client.
4. Launch the game or restart the server.

## Founding a Nation
To found a nation, gather **4 other players** who have previously logged onto the server and run:

`/nation create <name> <prefix> <player1> <player2> <player3> <player4>`

### Founding Rules
* **Name Length:** Nation names are capped at **32 characters**.
* **Unique Members:** You cannot list yourself or repeat the same player twice.
* **Recognized Players:** All 4 founding members must be valid players recognized by the server (previously logged in).
* **One Nation per Player:** Players already belonging to a nation cannot found or be drafted into another unless they leave first.
* **Note:** By default, one diamond is required to create a nation.  This can be edited or disabled in the config file.

## Next Steps
* View your nation's details with `/nation info <nation>`.
* Check [[Player Commands]] for day-to-day nation management or [[Items and Mechanics]] for crown rules.
# Configuration

Server administrators can customize **Civilization: Nations** through its NeoForge configuration file and persistent world data.

## Config File Location
* **Server Config:** `<world_folder>/serverconfig/nationsmod-server.toml`

> **Note:** Server configs are stored per-world inside the world's `serverconfig` directory. To apply default settings to newly created worlds, copy your configured file into the root `defaultconfigs/` folder.

## Available Settings
* **Nation Creation Payment:** The resource required to form a nation, by default one diamond, can be changed in amount, by which resource (including modded items), and disabled entirely.
* **nation_leaders.json:** While not a true config, it is a human readable JSON that can be edited if it becomes required.  Located in the world file.
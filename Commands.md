Whitelistd commands.

Tip: `<>` means sub-command, `[]` means value.

## whitelistd

Whitelistd management.

**Alias**: `wld`

**Usage**: `/whitelistd <add|remove|query> [name] [uuid]`

- `<add>` - Add the specific player to whitelist
- `<remove>` - Remove the specific player from whitelist
- `<query>` - Query whitelist using the specific player
- `[player]` - Name of the player
- `[uuid]` - (Optional) UUID of the player

**Usage**: `/whitelistd <on|off>`

- `<on>` - Turn whitelist on
- `<off>` - Turn whitelist off temporarily

## record

Record feature: add player name to whitelist and supplement UUID when this player joins the server for the first time.

Require `enableRecord` set to `true`, 

**Usage**: `/record [name]`

- `[name]` - Name of the specific player
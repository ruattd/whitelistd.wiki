Whitelistd commands.

Tip: `<>` means sub-command, `[]` means value.

## whitelistd

Whitelistd management.

**Alias**: `wld`

**Usage**: `/whitelistd <add|remove|query> [player]`

- `<add>` - Add the specific player to whitelist
- `<remove>` - Remove the specific player from whitelist
- `<query>` - Query whitelist using the specific player
- `[player]` - The specific player, supported formats: `PlayerName` or `PlayerName{UUID}`

**Usage**: `/whitelistd <on|off>`

- `<on>` - Turn whitelist on
- `<off>` - Turn whitelist off temporarily

## record

Record feature: add player name to whitelist and supplement UUID when this player joins the server for the first time.

Require `enableRecord` set to `true`, 

**Usage**: `/record [player]`

- `[player]` - The specific player, only supporting `PlayerName` format
**File location**: `[minecraft directory]` -> `config` -> `Whitelistd` -> `config.json`

## disableClientCheck

Disable the checking for client.

This check will detect client environment and automatically disable some features to make sure players who install the mod on client side can join single-player world.
You can disable the check if you think it doesn't matter.

**Default value**: `false`

**Supported values**: `true` / `false` [boolean]

## searchMode

The search mode for checking the whitelist.

e.g. Setting to `PLAYER_UUID` will make Whitelistd use the player's UUID to verify

**Default value**: `PLAYER_NAME_OR_UUID`

**Supported values**: `PLAYER_NAME` / `PLAYER_UUID` / `PLAYER_NAME_OR_UUID` [SearchMode]

## playerNameCaseSensitive

Case sensitive while verifying by player name.

**WARNING: Setting to `false` will make Whitelistd use lowercase names to store and verify,
so changing this may invalidate some items in the whitelist. Use it at your own risk.**

**Default value**: `true`

**Supported values**: `true` / `false` [boolean] 

## storageMode

Specify the implementation of search list storage.

**Default value**: `JSON`

**Supported values**: `JSON` / `HTTP` [StorageMode]

**See also**: [Data Storage](https://github.com/ruattd/whitelistd/wiki/Data-Storage)

## storageArgs

Arguments required by specific storage mode.

**Default value**: `[ "whitelist.json" ]`

**Supported values**: (Depends on storage mode) [Array&lt;String&gt;]

## enableRecord

Enable Record feature.

**Default value**: `true`

**Supported values**: `true` / `false` [boolean]

## permissionLevel

The permission level to use administration commands.

**Default value**: `2`

**Supported values**: Range from `1` to `4` in vanilla (or higher by some mod) [int]
Whitelistd supports 4 ways to store whitelist data: JSON, MySQL, MongoDB and HTTP API.

If they don't meet your needs, refer to [Development: SearchList](https://github.com/ruattd/whitelistd/wiki/Development#SearchList)

Current progress:
- [x] JSON
- [ ] MySQL
- [ ] MongoDB
- [ ] HTTP API

## JSON

The simplest way.

All data will be put into an object in server RAM and serialized to a JSON file for storage, and the file will be updated synchronously when the whitelist data is updated.

This way is most convenient for migration, but the porformance is the worst. At the same time, it involves a lot of RAM using and frequent file reading/writing oprations, so it is not suitable for large servers.

**SearchMode value**: `JSON`

**Arguments** (1): The JSON file path (relative to Whitelistd config directory)

## HTTP API

Use an API to add/remove/check whitelist.

This way is more suitable when you have something like an account server, you can provide an HTTP API for your Minecraft server to verify players.

In the URLs, `%p` will be replaced by the player's name, `%u` will be replaced by the player's UUID (or `null` if not exist).

**SearchMode value**: `HTTP`

**Arguments** (3): Three URLs for using HTTP API, including check/add/remove operations
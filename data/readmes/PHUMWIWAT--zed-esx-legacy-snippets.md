<p align="center"><img src="assets/logo.png" alt="ESX Legacy Snippets logo" width="128" height="128"></p>

# ESX Legacy Snippets for Zed

Write FiveM ESX Legacy scripts in [Zed](https://zed.dev) without keeping the ESX docs open in another tab.

Type `xPlayer.` or `ESX.Game.` in any `.lua` file. Zed lists the matching ESX function and inserts the call with tab stops for its arguments.

The extension has 138 snippets for client and server code, all in [`snippets/lua.json`](snippets/lua.json).

## What it covers

| Area | Examples |
| --- | --- |
| Setup | `ESX.SharedObject`, `ESX:playerloaded`, `ESX.GetPlayerData`, `ESX.PlayerData.job.name` |
| Server | `ESX.GetPlayerFromId`, `ESX.GetExtendedPlayers`, `ESX.RegisterServerCallback`, `ESX.RegisterUsableItem`, `ESX.RegisterCommand` |
| `xPlayer` | Money and accounts, inventory, weapons, job, group, coords, notifications (45 snippets) |
| `ESX.Game` | Spawning and deleting vehicles and objects, nearest player, ped or vehicle, vehicle properties, `DrawText3D` |
| `ESX.UI` | Menus, HUD elements, inventory item notifications, context menus |
| `ESX.Streaming` | Requesting models, anim dicts, particle assets, texture dicts, weapon assets |
| `ESX.Scaleform` | Breaking news, freemode messages, popup warnings |
| Helpers | `ESX.Math.Round`, `ESX.Math.GroupDigits`, `ESX.SetTimeout`, `ESX.DumpTable`, weapon lookups |

## Install

The extension is not on the Zed extension registry yet. Install it as a dev extension:

1. Clone this repository.
2. In Zed, open the command palette and run `zed: install dev extension`.
3. Select the cloned folder.
4. Open any `.lua` file and start typing `ESX` or `xPlayer`.

If you already have a published copy of this extension installed, Zed uses the dev copy instead.

## Use a snippet

Type a prefix in a Lua file, then pick the snippet from the completion list.

```lua
-- type: xPlayer.addMoney
xPlayer.addMoney(money)

-- type: ESX.SharedObject
ESX = exports['es_extended']:getSharedObject()
```

Press Tab to jump to the next argument. `$0` marks where the cursor ends up.

## Add or change a snippet

Every snippet is one entry in `snippets/lua.json`. `prefix` is what you type, `body` is what gets inserted. Without a `prefix`, Zed uses the entry name.

```json
{
  "Get shared object": {
    "prefix": "ESX.SharedObject",
    "body": ["ESX = exports['es_extended']:getSharedObject()", "$0"],
    "description": "ESX shared object"
  }
}
```

Write a literal `$` as `\\$`, or Zed reads it as a tab stop.

Reload the dev extension in Zed to see your change.

## Contributing

Pull requests are welcome, especially for ESX Legacy functions that have no snippet yet. Keep one snippet per function, and name the prefix after the function the way ESX spells it.

## License

See [LICENSE](LICENSE).

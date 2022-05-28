# Using Content Patcher
This mod is designed with Content Patcher in mind. You can use Content Patcher to add new totems and destinations to the warp network. You can find an example mod [here](#https://www.nexusmods.com/stardewvalley/mods/8567?tab=files). This mod also currently provides a single token. 

## Warp Destinations
Warp destinations can be added or modified by targeting `Data/WarpNetwork/Destinations`. The key/name defines the 'id' of the destination, which is used to uniquely identify a specific destination. IDs prefixed with underscores (`_`) are reserved for internal use, and should not be used. IDs must not contain spaces or other whitespace characters. Each destination also has the following properties:

* `location`: This is the id of an existing in-game location that this destination represents.
* `x`: The horizontal position to warp to, in tile coordinates. Must be greater than or equal to 0. (optional, default 0.)
* `y`: The vertical position to warp to, in tile coordinates. Must be greater than or equal to 0. (optional, default 1.)
* `enabled`: Whether the destination is enabled or not. Typically, whether or not it shows up in the menu when the network is accessed. (optional, default is false)
* `label`: The user-friendly name for the destination. Should be localized.
* `overridemapproperty`: Whether or not this destination should respect the `WarpNetworkEntry` map property or not. (optional, default false.)
* `alwayshide`: Whether or not this destination should always be hidden from the warp menu. (optional, default false.)
* `icon`: The path where the icon for the destination can be found, relative to `Data/WarpNetwork/Icons/`. (optional)

While this can be used to alter warp destinations from the base game, it is recommended to instead use the provided map/tile properties for these.

Additionally, Warp Network provides a utility command that will create a valid JSON destination entry for your current position and location and copy it to your clipboard. It can be used by entering `warpnet json` into the SMAPI console.

## Warp Items
Similarly, warp items (totems) can be added or modified by targeting `Data/WarpNetwork/WarpItems`. The key/name is the # id of the item you want to register as a totem, in text form, or the DGA ID if you are using Dynamic Game Assets. (ex: `author.mymodid/My Custom Item`) If using a JSON Assets item, you will want to use the `spacechase0.JsonAssets/ObjectId` token for this. Each totem entry also has the following properties:

* `destination`: The id of the destination you want this totem to warp to, or `_all` if you would like to show the warp menu instead.
* `ignoredisabled`: Whether this item should always warp the player, or only warp the player when the corresponding destination is enabled. (optional, default `false`.)
* `consume`: Whether or not the item should be consumed on use. (Optional, default `true`.)
* `color`: The color of the screen flash when warping. (optional, default `"#ffffff"`). Any of these formats are valid:
	* A six or eight digit hexadecimal number prefixed with `#`. (`#rrggbb`/`#rrggbbaa`).
	* Three or four decimal (regular) numbers separated by commas. (`r,g,b`/`r,g,b,a`). (ignores whitespace)
	
Note that this can also be used to alter the warp totems from the base game.

## Tokens
This mod currently provides a single token (`MenuEnabled`) which can be used to determine whether or not a user has the warp menu enabled. It always has a value that is either "true" or "false". It can be used, for example, like this:

```
"When": {
	"tlitookilakin.warpnetwork/MenuEnabled": "true"
}
```

## Map/Tile Properties
While the above can provide metadata to the warp network, map/tile properties are used to interact with the Warp Network. This mod provides one new map property, and two new tile actions (which can be used with the `action` and `touchaction` tile properties.)

### WarpNetworkEntry
This is a map property that can be used to override the coordinates for destinations targeting this location. If you want to move the warp statues on the maps from the base game, this property should be used instead of modifying the destinations directly.

This property is composed of an X and Y tile coordinate, separated by a space. Each must be greater than zero and less than the size of the map.

### WarpNetwork
This is a tile action with one optional parameter, being the id of the destination the Warp Network is being accessed from. If present, this destination will be excluded from the menu, and the menu will not open if that destination is disabled and accessing the network from disabled destinations is not enabled in the Warp Network config.  You can also use `_force` as the destination name to force the warp network to display all destinations, regardless of whether they are disabled or not.

### WarpNetworkTo
This is a tile action with one required and one optional parameter. This action will directly warp the player to a specific destination without displaying the warp menu. The first parameter is the id of the destination. If the second parameter is present (with any value), the enabled/disabled status of the destination will be ignored and the player will always be warped.
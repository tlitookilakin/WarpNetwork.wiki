# Using the API
This mod provides its own API through SMAPI for other c# mods. It provides hooks for adding new destinations, adding custom handlers, and a few miscellaneous utilities. If you don't know how to load an API, I recommend reading [the wiki page](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Integrations#Using_an_API) first, as this page is a reference and not a guide.

The full list of functions can easily be found by looking at the [API interface](https://github.com/tlitookilakin/WarpNetwork/blob/master/WarpNetwork/IWarpNetAPI.cs). The names should be fairly self-explanatory.

## Destinations & Items
While the API provides a number of functions for manipulating destinations & items, these currently only work on destinations/items added via the API itself. However, adding a destination or item via the API **will** override any existing entry with the same ID. Keep in mind that these functions are provided for convenience, and the recommended method for adding or altering destinations is still via Content Patcher or an equivalent `IAssetEditor`.

## Custom Destinations
While there are only two functions for dealing with custom destinations, they are one of the more powerful features of this mod. Custom destinations, instead of warping to a predefined point, will call your own code whenever the player tries to warp there. This can be used to add more complex behavior, like the [Deepwoods Integration](https://github.com/tlitookilakin/WarpnetDeepwoods) addon. Custom destinations with the same ID as other destinations will override them. Custom destinations cannot be modified after creation, only removed or overwritten.

## Utility functions
The API also provides several utility functions:

* `CanWarpTo` returns a boolean indicating whether or not the local player can warp to the destination of the given ID, or `false` if a destination with that ID does not exist.
* `DestinationExists` returns a boolean indicating whether or not a destination with that ID exists
* `DestinationIsCustomHandler` returns a boolean indicating whether or not the destination with that ID is a custom destination
* `WarpTo` will attempt to use the warp network to teleport the local player to the destination of the given ID, returning `true` when successful and otherwise `false`.
* `ShowWarpMenu` will attempt to display the warp network menu.
* `GetDestinations` will return a list of registered destination IDs
* `GetItems` will return a list of registered warp item IDs as strings
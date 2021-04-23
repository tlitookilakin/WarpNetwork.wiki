# Configuration
Here's what all of the config options do:

### VanillaWarpsEnabled -
When to automatically enable the warp destinations from the base game (excluding the farm). 

* `Never` means they will be disabled (and inaccessible) by default.
* `AfterObelisk` means each will be enabled after a corresponding obelisk is built on the farm.
* `Always` means they will always be enabled and accessible. Note that this gives immediate access to Ginger Island and the Desert, which may not be desirable.

Even if disabled, these warps can still be enabled by other mods using content patcher.

### FarmWarpEnabled -
When to automatically enable the farm.

* `Never` means the farm will be disabled (and inaccessible) by default.
* `AfterObelisk` means it will be enabled after at least one of any kind of obelisk is built on the farm.
* `Always` means it will always be enabled and accessible.

Even if disabled, the farm warp can still be enabled by other mods using content patcher.

### AccessFromDisabled -
If the warp network should be accessible from destinations that are disabled.

* `true` means the warp network can be accessed from all statues, whether they are disabled or not.
* `false` means the warp network is inaccessible from disabled destinations.

Note that if return scepter integration is enabled, it can still be used from anywhere regardless of this setting.

### AccessFromWand -
If using the Return Scepter should access the warp network instead of teleporting the user to their home.

* `true` means this mod will override the default behavior of the return scepter and open the warp network menu instead
* `false` means the behavior of the return scepter is unmodified.

Note- the farm destination will always be accessible from the return scepter if it exists. Additionally, if warping to the farm via the warp network while holding a return scepter, you will always be warped to your front door, rather than the farm's warp point, to preserve vanilla behavior. (These only apply if this option is enabled.)

### PatchObelisks -
If this mod should redirect warps targeted at the vanilla warp points.

* `true` means all warps pointed to the vanilla warp points (including obelisks) will redirect to the corresponding destination coordinates.
* `false` means warps will not be redirected.

This should be enabled if you are modifying any of the vanilla destinations, otherwise warps from Obelisks (or other mods) will continue to use the default hardcoded coordinates.

### MenuEnabled -
Whether or not the warp network menu should be enabled at all.

* `true` means the player can use this mod as normal
* `false` means the player will never be able to open the warp network menu, and access points will not be placed automatically.

If you only want to use this mod as a framework, you can disable the menu.
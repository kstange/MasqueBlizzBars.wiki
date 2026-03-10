This is a list of known issues for Masque Blizzard Bars including notes for any workarounds or prospects for getting a fix.

## Limitations Due to Blizzard

- Background and slot artwork in Classic may clash with skins, but it is not layered like in Modern WoW so it can't be effectively hidden

## Limitations Due to Masque

- Cooldown Manager alert animations are unsupported and does not follow the shape of the icon
  - There is no support for this animation in Masque or any skins at this time
- Tracked Buffs pandemic alert animations are unsupported and do not follow the shape of the icon
  - There is no support for this animation in Masque or any skins at this time
- Cooldown Manager active spell timer swipe is not gold
  - Masque overrides any attempt to set the swipe color, forcing both cooldowns and active timers to appear the same
  - There is no workaround for this available but Masque's author is considering changes
- Tracked Buffs and Tracked Bars have no border (known as the Normal texture) when using Blizzard Classic or Blizzard Modern skins
  - This is by design because these bars are flagged as buffs bar, and Blizzard's buff bar style has no border
  - You may manually edit these skins to remove the `Aura = Hidden,` line from the `Normal` section of the skin

## Cooldown Manager Addon Compatibility

- Changing the layout and position of Cooldown Manager bars is unsupported
  - Only icons that were created by Blizzard inside the original bar will be skinned and they will be grouped by their original bar association
  - Additional icons or bar groups created by addons will not be recognized or skinned
- Skinning functionality in Cooldown Manager addons will cause conflicts with Masque
  - If supported, disable the skinning functionality in your Cooldown Manager addon
  - Alternatively, disable skinning by Masque Blizzard Bars for Cooldown Manager bars if your Cooldown Manager has skinning enabled
  - Consider asking the addon author to add direct Masque support or automatically disable skinning if Masque Blizzard Bars is loaded

## General Known Issues and Limitations

- There are no known issues or limitations without an external cause at this time


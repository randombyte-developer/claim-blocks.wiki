Please read the page about the [Permissions](https://github.com/randombyte-developer/claim-blocks/wiki/Permissions) before.

There are no commands. Everything is done with permissions and configs. After installing this plugin alongside a permission and supported protection plugin you will likely have to edit the config at `config/claim-blocks/general.conf`. Setup the [permissions](https://github.com/randombyte-developer/claim-blocks/wiki/Permissions) and you are done!

### Config
The config is mostly self-explaining. Some explanations:
- Normally the claims are a cuboid, this can be changed with these config nodes:
  - `beacons.vertical-range`: -1 for max. build height, 0 for the default cuboid range in height, any other positive integer for that specific value. You want to set this value if all beacons(regardless of the level) should have the same vertical protection range.
  - `ranges.<index>.horizontal-range` and `ranges.<index>.vertical-range`, the size of the claims is up to you,
- The `messages` are tried to be send to the player when he leaves or enters a claim, this depends on the protection plugin. The messages can be formatted like this: [kosp's wiki](https://github.com/randombyte-developer/kosp/blob/master/InstructionsForPluginUsers.md#texts-)
- `ranges` are the different types of claim blocks, you add some by copying existing ones and modifying them.
  - `block`: the block type the claim block is
  - `shifting`, as the docs say: `Shifts the created claim instead of centering it around the claimblock`. *Be careful not to shift the claim that far away that the claim block is outside the claim!*

### Usage
- Place a claim-block -> claim created! That was easy.
- Place a beacon block -> drops after some time because there is no base/pyramid underneath
- Place a beacon block on a pyramid of beacon base blocks -> after some time the claim is created
- Remove/Add a beacon base block, essentially changing the beacon level -> after some time the beacon drops, re-place it to re-register it, this has to be done when the beacon level changes
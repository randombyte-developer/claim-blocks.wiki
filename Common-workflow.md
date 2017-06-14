Please read the page about the [Permissions](https://github.com/randombyte-developer/claim-blocks/wiki/Permissions) before.

There are no commands. Everything is done with permissions and configs. After installing this plugin alongside a permission and supported protection plugin you will likely have to edit the config at `config/claim-blocks/general.conf`.
The config is mostly self-explaining. Some explanations:
- Normally the claims are a cuboid, this can be changed with these config nodes:
  - `beacons.vertical-range`: -1 for max. build height, 0 for the default cuboid range in height, any other positive integer for that specific value. You want to set this value if all beacons(regardless of the level) should have the same vertical protection range.